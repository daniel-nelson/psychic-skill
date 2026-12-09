# Psychic Workers - Background Jobs

## Overview

Psychic Workers is built on **BullMQ** (Redis-based job queue). It provides type-safe backgrounding of service and model methods, with automatic retry, priority levels, scheduled/cron jobs, multiple named queues, and queue-based rate limiting.

Background work should be used to offload costly, process-intensive, or failure-prone operations from the web server, keeping API responses fast and resilient (e.g. an external service may be temporarily down, which would result in an API error, but a background job will simply retry).

### Base Classes

- **`ApplicationBackgroundedService`** - For static method backgrounding
- **`ApplicationBackgroundedModel`** (extends Dream) - For model instance method backgrounding (transparently handles serializing the model global name and id and calling the backgrounded method on the instantiated model)
- **`ApplicationScheduledService`** - For recurring/cron-based jobs

Give each service its own file under `src/app/services/` and make it the default export: discovery registers only that export ([console.md](console.md#auto-imported-services)), and registration gives the class the global name its jobs are queued under. The file hierarchy follows the inheritance chain, as STI's `Room/Bedroom.ts` does: a service that extends `ApplicationBackgroundedService` or `ApplicationScheduledService` sits at the top or in a domain folder (`Host/OnboardingService.ts`), and one that extends another service lives in that service's namespace, so `BookingReminderService extends ReminderService` is `ReminderService/BookingReminderService.ts`. Moving a service's file renames it: jobs queued under its old path fail, and its old schedules keep firing until `ApplicationScheduledService.unschedule` removes them.

## Backgrounding Service Methods

Services are the preferred way to background work. The pattern is:

1. A **public entry method** receives rich objects (e.g., model instances), extracts serializable identifiers, and calls `this.background(...)`.
2. An **implementation method** (prefixed with `_`) receives only serializable arguments (strings, numbers), looks up any needed models, and does the work.

This two-method pattern lets the service encapsulate its implementation and expose an expressive API — callers just write `await IntercomSyncService.syncHost(host)` without knowing or caring that the work is backgrounded, how arguments are serialized, or what the worker does internally. As a secondary benefit, it also handles the constraint that background job arguments must be serializable to Redis (model instances and complex objects cannot pass through the queue).

```typescript
import ApplicationBackgroundedService from './ApplicationBackgroundedService.js'

export default class IntercomSyncService extends ApplicationBackgroundedService {
  // Public entry point — called from application code
  public static async syncHost(host: Host) {
    await this.background('_syncHost', host.id)
  }

  // Implementation — called by the worker
  public static async _syncHost(id: string) {
    const host = await Host.find(id)
    if (!host) return
    // ...sync host to intercom
  }

  // Optional: configure priority and/or workstream
  public static override get backgroundJobConfig() {
    return { workstream: 'Intercom' }
  }
}

// Usage from application code (e.g., a controller or model hook):
await IntercomSyncService.syncHost(host)
```

**`backgroundJobConfig` sets the class's defaults; only `priority` can be overridden per call.** `backgroundWith(opts, method, ...args)` takes `{ delay, priority }`, and `opts.priority` replaces the getter's priority for that one job, whether or not the service carries a `workstream` (see [Priority Levels](#priority-levels)).

`opts` carries no routing. To isolate a subset of a service's jobs onto their own workstream, **extract those methods into a separate backgrounded service** with its own `backgroundJobConfig`; splitting the class is the only mechanism.

**Key rules:**
- **NEVER pass model data as background job arguments.** Almost always pass only the model's ID and look up the record in the implementation method. This applies to any data stored in a Dream model. Passing model data as arguments has serious downsides: it bloats Redis memory (a full JSON payload vs. a single ID string), loses all type information when serialized to JSON (e.g., Dream date/time objects become plain strings, enums become untyped values), and creates a snapshot that is immediately stale if the record is updated after the job is queued. The only arguments to `this.background(...)` should be IDs and simple scalar values (strings, numbers, booleans) that are not sourced from model columns. For model instance methods, `ApplicationBackgroundedModel` handles this automatically by storing only the primary key.
- **A composed scalar argument is still model-sourced data if a secret is baked into it.** A string that embeds a live credential — a bearer token, a signed URL, a password-reset link — passes the letter of "simple scalar value" while still writing that secret into every place a job argument lands: BullMQ/Redis job retention, and any queue dashboard or error-monitoring tool that logs job arguments on failure. Defer minting the sensitive part to the implementation method instead: pass only the id(s) needed to look the record up, and construct the token or link from inside the backgrounded method, where it is never serialized as a job argument.

  ```typescript
  // Wrong — the signed URL (with its embedded token) is stored as a job argument
  export default class BookingMailerService extends ApplicationBackgroundedService {
    public static async sendConfirmation(booking: Booking) {
      const confirmationUrl = await booking.mintConfirmationUrl()
      await this.background('_sendConfirmation', booking.guestId, confirmationUrl)
    }

    public static async _sendConfirmation(guestId: string, confirmationUrl: string) {
      const guest = await Guest.find(guestId)
      if (!guest) return
      // ...email guest the confirmationUrl
    }
  }

  // Right — only the booking id crosses the queue; the token is minted inside the job
  export default class BookingMailerService extends ApplicationBackgroundedService {
    public static async sendConfirmation(booking: Booking) {
      await this.background('_sendConfirmation', booking.id)
    }

    public static async _sendConfirmation(bookingId: string) {
      const booking = await Booking.find(bookingId)
      if (!booking) return
      const confirmationUrl = await booking.mintConfirmationUrl()
      // ...email booking.guest the confirmationUrl
    }
  }
  ```
- **Use `find` (not `findOrFail`) in background job implementations**, and return early when the record is not found. Model deletion is a normal part of many application flows — a record may be deleted between when the job was queued and when the worker picks it up. Using `findOrFail` would throw an error, causing the job to be retried repeatedly for ~6 days before finally failing, wasting resources on a record that will never exist again.
- **Every dispatch appends the BullMQ `Job` as a final argument, and no parameter may carry a default or a `?`.** `this.background(...)` and `this.backgroundWith(...)` pass only the arguments before it, and a method that wants the `Job` takes it as a final parameter (see [Job Logging](#job-logging)). Give the last parameter a default or a `?` and the appended `Job` lands in that slot instead: the default never applies, and the method runs with a `Job` where it expected its own value — in specs too, which dispatch through the same path. The prohibition is deliberately wider than the failure, so the safe shape is never in question. Scheduled methods are dispatched the same way but must not declare the `Job`: `schedule()` requires every parameter the method declares, so a final `job: Job` becomes an argument the call site has to pass. A parameter added later receives the `Job` in every job queued before the deploy, which delayed jobs and retries keep for days, and neither TypeScript nor specs see it. Read it defensively, falling back to the method's prior behavior: `typeof channel === 'string' ? channel : 'email'`. In a method that also declares the `Job`, those jobs leave `job` undefined and put the `Job` in the new slot, so take it from there too.
- Always call the public entry method from application code, not `this.background(...)` directly from outside the service.

## backgroundWith

`backgroundWith({ delay, priority }, method, ...args)` is the per-call form. `delay` queues the job to run at least that far in the future, supporting `seconds`, `minutes`, `hours`, and `days`; `priority` overrides `backgroundJobConfig` for that job. Both are optional, and either may be used alone.

```typescript
export default class PlacePhotoProcessingService extends ApplicationBackgroundedService {
  public static async processUpload(placePhoto: PlacePhoto) {
    // Wait for S3 upload to propagate before processing
    await this.backgroundWith({ delay: { seconds: 15 } }, '_processUpload', placePhoto.id)
  }

  public static async _processUpload(placePhotoId: string) {
    const placePhoto = await PlacePhoto.find(placePhotoId)
    if (!placePhoto) return
    // ...process the image
  }
}
```

Use a `delay` when:
- A job may be queued before an external dependency is ready (e.g., waiting for a direct-to-S3 upload to exist before image processing begins)
- You want to add a grace period before processing

### Debounce with jobId

`delay` carries an optional `jobId`, which gives debounce behavior. While a job with the same `jobId` is waiting out its delay, re-backgrounding replaces it, discarding the earlier call's arguments, and restarts the delay from the current time. The exception is the last second of the delay: a call then leaves the pending job to run and queues a second one. There is no maximum wait: calls that keep arriving closer together than the delay minus one second postpone the job indefinitely, so work that must run within a limit needs its own stored first-owed time.

Debounce guarantees the job runs at least once, at or after the moment it was last scheduled. It is for collapsing repeated expensive work when events fire in quick succession, not for guaranteeing the work happens only once, so write the handler to read current state and tolerate a second run. Re-arming the same `jobId` from inside the job's own running handler is safe.

The debounce delay must be at least 3 seconds; a shorter one throws.

If the timing itself is what matters rather than the collapsing, reach for a scheduled job with a datetime check on the model instead.

```typescript
export default class IntercomSyncService extends ApplicationBackgroundedService {
  public static async syncHost(host: Host) {
    await this.backgroundWith(
      { delay: { minutes: 2, jobId: `intercom-sync-host-${host.id}` } },
      '_syncHost',
      host.id
    )
  }

  public static async _syncHost(id: string) {
    const host = await Host.find(id)
    if (!host) return
    // ...sync host to intercom
  }
}
```

## Backgrounding Model Instance Methods

Models extending `ApplicationBackgroundedModel` can background both static and instance methods. For instance methods, Psychic stores the primary key and looks up the model when the worker picks up the job.

**Use this only when the model itself needs to background its own methods.** For most use cases, prefer a backgrounded service instead.

```typescript
export default class Host extends ApplicationBackgroundedModel {
  // Static method
  public static async processAll(batchSize: number) {
    // ...
  }

  // Instance method
  public async sendNotification(message: string) {
    // Runs on a specific host instance
  }

  public static override get backgroundJobConfig() {
    return { workstream: 'host-processing', priority: 'default' as const }
  }
}

// Static method backgrounding
await Host.background('processAll', 100)

// Instance method backgrounding — Psychic stores the primary key
// and re-fetches the model when the worker picks up the job
const host = await Host.findOrFail(id)
await host.background('sendNotification', 'Hello!')
```

## Critical Pattern: Use AfterCommit Hooks

**ALWAYS use after-commit lifecycle hooks (`@deco.AfterCreateCommit`, `@deco.AfterUpdateCommit`, or `@deco.AfterSaveCommit`) instead of the regular hooks (`@deco.AfterCreate`, `@deco.AfterUpdate`, or `@deco.AfterSave`) when queuing background work from a Dream lifecycle hook.** This applies to any enqueue path: calling a backgrounded service, calling `this.background(...)` on an `ApplicationBackgroundedModel`, or calling another model/service method that queues the job. Regular hooks run before an enclosing transaction commits, so the worker may pick up the job before the commit — meaning the record either doesn't exist yet after create, or still has stale persisted data after update.

```typescript
// CORRECT — job runs after the transaction commits, so the worker can find the record
@deco.AfterCreateCommit()
public async notifyCreation(this: Place) {
  await NotificationService.placeCreated(this)
}

// WRONG — job may run before the transaction commits
@deco.AfterCreate()
public async notifyCreation(this: Place) {
  await NotificationService.placeCreated(this)
}
```

### Imperative Form: Never Enqueue from Inside an Active Transaction

The same race applies to **services** that take a `txn` parameter and call `background()` directly. BullMQ is not transactional with Postgres — anything you enqueue from inside an open transaction is visible to workers immediately, but the records you just created via `txn(txn).create(...)` are not yet visible to other connections. The worker dequeues, calls `Model.find(id)`, gets `null`, and silently returns success. The job is marked complete, no retry, data stranded.

```typescript
// WRONG — bgjob races the transaction commit
await ApplicationModel.transaction(async txn => {
  const placePhoto = await PlacePhoto.txn(txn).create({ ... })
  await PlacePhotoProcessingService.processOne(placePhoto)
  // ↑ Redis sees the job NOW; Postgres won't see `placePhoto` until commit
})

// RIGHT — enqueue after commit
const placePhoto = await ApplicationModel.transaction(async txn =>
  PlacePhoto.txn(txn).create({ ... })
)
await PlacePhotoProcessingService.processOne(placePhoto)

// ALSO RIGHT — let the model's @AfterCreateCommit hook do the enqueue
// (don't ALSO do it manually inside the txn)
```

**Red flag:** if a service takes a `txn` parameter AND its method body contains `background(`, it is almost always a bug.

### Work that must not be lost after a commit

A commit hook's enqueue can fail after its write commits ([models.md](models.md#after-commit-hooks-run-after-transaction-commits)), and a deploy or crash can land between a commit and the job meant to follow it. When losing that work costs something real, such as the charge for a confirmed booking, let two timestamps hold it: the confirming write sets `chargeInitiatedAt`, the job stamps `chargeCompletedAt` after the gateway call, and a booking with the first and not the second is owed whatever became of its job. The commit hook is the fast path; a sweep that re-enqueues every owed booking is the guarantee.

```typescript
await Booking.where({ id: booking.id, status: 'pending' })
  .update({ status: 'confirmed', chargeInitiatedAt: DateTime.now() }, { lock: true })

// models/Booking.ts
@deco.AfterUpdateCommit({ ifChanged: ['chargeInitiatedAt'] })
public async chargeGuest(this: Booking) {
  if (this.chargeInitiatedAt) await BookingChargeService.charge(this)
}

// services/BookingChargeService.ts
// the gateway keeps an idempotency key for 24 hours; stay inside that
const keyWindowStart = () => DateTime.now().minus({ hours: 20 })

export default class BookingChargeService extends ApplicationBackgroundedService {
  public static async charge(booking: Booking) {
    await this.background('_charge', booking.id)
  }

  public static async _charge(bookingId: string) {
    const booking = await Booking.findBy({
      id: bookingId,
      chargeInitiatedAt: range(keyWindowStart()),
      chargeCompletedAt: null,
    })
    if (!booking) return
    await PaymentGateway.charge(booking, { idempotencyKey: `booking-charge-${booking.id}` })
    await booking.update({ chargeCompletedAt: DateTime.now() })
  }

  // called by ScheduledJobs.everyMinute, registered with schedule('* * * * *', 'everyMinute')
  public static async chargeOwed() {
    await this.background('_chargeOwed')
  }

  public static async _chargeOwed() {
    await Booking.where({
      // leave the last two minutes to the commit hook's fast path
      chargeInitiatedAt: range(keyWindowStart(), DateTime.now().minus({ minutes: 2 })),
      chargeCompletedAt: null,
    }).findEach(async booking => {
      await this.charge(booking)
    })
  }
}
```

`_charge`'s lookup only skips work no longer owed: overlapping runs both pass it, and a charge can succeed before `chargeCompletedAt` is saved, so the key is what makes a repeat harmless. It does so only while the gateway keeps the key, commonly 24 hours; past that a repeat is a new charge, so the job and the sweep both stop at 20 hours. Report anything owed beyond that for a person to reconcile against the gateway, from its own scheduled task with a cutoff an hour past the window, so it never reports a booking a job may still charge. A write that ends the obligation, such as a cancellation, clears `chargeInitiatedAt` in the same write, so neither the job nor the sweep picks the booking up. When adding the columns to a table that already holds charged bookings, any `chargeInitiatedAt` you backfill needs `chargeCompletedAt` beside it, so only new confirmations read as owed.

## Never Rescue Exceptions Inside Backgrounded Services

Inside any class extending `ApplicationBackgroundedService` or `ApplicationBackgroundedModel`, the bar for adding a `try/catch` is much higher than [Critical Rule 13](SKILL.md#critical-rules). The default is **no catch, ever**, and you need a named, justified reason to deviate.

BullMQ relies on thrown exceptions to detect failure. A caught-and-not-rethrown error inside a backgrounded method causes the job to be marked successful, which means:

- No failed-job marker in BullMQ
- No automatic retry
- The work is silently lost and only discoverable by reading worker logs

Throwing is how a job reports that it did not finish — it is not how the app tells a human. When a justified catch handles its expected error and the method returns normally, the job completes and never reaches BullMQ's `failed` set, so report the event to your error-reporting service — Sentry, for instance — right there in the handling code. Rethrowing to put it somewhere a human looks buys days of backoff retries of something that already will not succeed: retrying is the queue's job, alerting is the app's.

```typescript
// WRONG — log-and-continue inside a backgrounded service
public static async _importAll(placeIds: string[]) {
  for (const placeId of placeIds) {
    try {
      await this.importOne(placeId)
    } catch (error) {
      console.error('Failed:', error)  // ← BullMQ never sees this; job marks success
    }
  }
}

// RIGHT — let the first failure propagate, let BullMQ retry the whole job
public static async _importAll(placeIds: string[]) {
  for (const placeId of placeIds) {
    await this.importOne(placeId)
  }
}

// ALSO RIGHT — fan out to per-record jobs, each retried independently by BullMQ
public static async importAll(places: Place[]) {
  for (const place of places) {
    await this.background('_importOne', place.id)
  }
}
```

If your motivation for adding a catch is "I want to be resilient to one bad input out of many", the right answer is **separate background jobs per input**. A try/catch loop inside a single job that fakes per-iteration success gives up the retry property entirely.

The one catch that carries a named, justified reason is a narrow one matching a single expected error type, where the service takes over the retry itself — see [App-Owned Retry Budgets](#app-owned-retry-budgets).

## Fanning Out Background Jobs for Very Large Record Sets

When you need to background work across a very large number of records (hundreds of thousands to millions), don't enqueue all individual jobs up front.

The idiomatic pattern is a **two-level fan-out** using `pluckEach` and priority levels:

1. A kickoff job uses `pluckEach` to pluck IDs in batches (default batch size is 1000).
2. For each batch, it enqueues an **expander job** (priority `last`) with just that batch of IDs.
3. Each expander job loads its batch and enqueues an **individual worker job** (priority `not_urgent`) per record.
4. Each individual worker job loads the record and does the real work.

Keep both tiers of the fan-out below `default`. A bulk run's individual jobs vastly outnumber ordinary application work, and if they run at `default` priority they compete directly with it — routine, more-important-than-bulk jobs queue up behind however many thousand photos are left to reprocess. Bulk work belongs entirely under `not_urgent`/`last` so it only fills otherwise-idle worker slots.

Because expanders run at `last` priority, they only claim worker slots when no `not_urgent`-priority individual jobs are pending. With 10 worker slots (`workerCount × concurrency`), that means at most ~10 batches are expanded at a time (producing ~10,000 individual jobs in flight), and the individual jobs are drained before more batches are expanded. The individual-job backlog stays bounded regardless of the total record count.

```typescript
// services/ReprocessAllPlacePhotosService.ts
import PlacePhotoProcessingService from './PlacePhotoProcessingService.js'

export default class ReprocessAllPlacePhotosService extends ApplicationBackgroundedService {
  public static override get backgroundJobConfig() {
    return { priority: 'last' as const }
  }

  // Step 1: kickoff — iterates the table in batches and enqueues one expander per batch
  public static async reprocessAll() {
    await this.background('_reprocessAll')
  }

  public static async _reprocessAll() {
    let batch: string[] = []
    await PlacePhoto.pluckEach('id', async id => {
      batch.push(id)
      if (batch.length >= 1000) {
        await this.background('_expandBatch', batch)
        batch = []
      }
    })
    if (batch.length > 0) await this.background('_expandBatch', batch)
  }

  // Step 2: expander — fans the batch into individual worker jobs
  public static async _expandBatch(ids: string[]) {
    await PlacePhoto.where({ id: ids }).findEach(async placePhoto => {
      await PlacePhotoProcessingService.processOne(placePhoto)
    })
  }
}
```

```typescript
// services/PlacePhotoProcessingService.ts
export default class PlacePhotoProcessingService extends ApplicationBackgroundedService {
  public static override get backgroundJobConfig() {
    return { priority: 'not_urgent' as const }
  }

  // Step 3: individual worker — loads the record and does the actual work
  public static async processOne(placePhoto: PlacePhoto) {
    await this.background('_processOne', placePhoto.id)
  }

  public static async _processOne(placePhotoId: string) {
    const placePhoto = await PlacePhoto.find(placePhotoId)
    if (!placePhoto) return
    // ...do the real work
  }
}
```

Key points:

- **`pluckEach` selects only the `id` column** — no hydration, minimal memory.
- **Priorities create natural backpressure.** Expanders (`last`) yield to individual jobs (`not_urgent`), so the in-flight count of individual jobs never exceeds roughly `worker_count * concurrency * batch_size`. Priority orders worker slots; it does not throttle a running job's request rate. To bound pressure on an external service, put those jobs on a named workstream with a [`rateLimit`](#rate-limiting).
- **The expander and individual-worker services must route to the same queue.** Priority is only meaningful within a single BullMQ queue: jobs in different queues have separate worker pools and never compete for the same slots, so putting expanders and individual jobs on different queues silently defeats the backpressure — each queue just drains independently, and you're back to unbounded fan-out.
- **To isolate this fan-out to its own queue** (keeping it off the default queue entirely, so it can't crowd out unrelated `not_urgent`/`last` work there — a [check-in/heartbeat job](#priority-levels) at `last` waits behind every expander enqueued before it, for most of a long run), route both the expander and the individual-worker service to the same named `workstream`. Their jobs then share one queue and, on BullMQ Pro, one group, so the expander/individual backpressure survives the isolation on open-source BullMQ and on Pro alike.
- **If the kickoff is interrupted,** only the expanders already enqueued will run, and if the kickoff job itself is retried it will re-pluck from the beginning — so every ID already enqueued in a batch is enqueued again, and `_processOne` redoes that record's work when the record is still there. When repeating a record's work is expensive, stamp a datetime column on the record as each one finishes and filter the kickoff's `pluckEach` query on it, so a re-pluck skips what is already done.
- **Individual jobs still follow the standard rule of passing IDs, not model instances.** Hydrate inside `_processOne`.

## Priority Levels

The priority of each backgrounded service/model is customizable via `backgroundJobConfig`:

```typescript
type BackgroundQueuePriority = 'urgent' | 'default' | 'not_urgent' | 'last'
// Maps to BullMQ numeric priority: 1 (urgent), 2 (default), 3 (not_urgent), 4 (last)
```

**Priority ordering and workstreams compose.** When a `backgroundJobConfig` sets a `workstream` (or a `groupId`), open-source BullMQ still gets the priority number as the job's top-level `priority`, the only one it reads, so a service gets workstream isolation and priority ordering together.

```typescript
export default class FileImportService extends ApplicationBackgroundedService {
  public static override get backgroundJobConfig(): BackgroundJobConfig<ApplicationBackgroundedService> {
    return { priority: 'not_urgent' }
  }
}
```

On BullMQ Pro, a backgrounded job with a `workstream` or `groupId` carries its priority as `group.priority` alone, which orders it among the jobs of its own group, not against other groups. Running Pro means passing `QueuePro` and `WorkerPro` as the `Queue` and `Worker` providers in the workers initializer (see [Worker Configuration](#worker-configuration)).

Use `last` for check-in/heartbeat jobs (e.g., Dead Man's Snitch) so they only run after all other work is processed, giving confidence that the queue is healthy. Keep bulk work — like the [fan-out pattern](#fanning-out-background-jobs-for-very-large-record-sets) — off `default`, so a large bulk run doesn't hold up genuinely important application jobs at that tier.

## Scheduled/Cron Jobs

Classes extending `ApplicationScheduledService` can schedule recurring work using cron expressions via BullMQ:

```typescript
import ApplicationScheduledService from '../ApplicationScheduledService.js'

export default class ScheduledJobs extends ApplicationScheduledService {
  public static async scheduleAllJobs() {
    await this.schedule('0 * * * *', 'processHour')     // Every hour
    await this.schedule('0 9 * * *', 'dailyReport')     // 09:00 UTC daily
  }

  public static async processHour() {
    await HourProcessor.process(DateTime.now())   // enqueues and returns
  }

  public static async dailyReport() {
    await ReportService.generateDaily()           // enqueues and returns
  }
}
```

### Call `scheduleAllJobs()` yourself, from `db/seed.ts`

Nothing registers your schedules for you. A service that defines `scheduleAllJobs()` and never has it called registers nothing, and every cron job silently never runs. Call it from `db/seed.ts`:

```typescript
// db/seed.ts
import ScheduledJobs from '#services/ScheduledJobs.js'

export default async function seed() {
  if (AppEnv.isTest) return
  await ScheduledJobs.scheduleAllJobs()
}
```

`schedule()` upserts (keyed `` `${globalName}:${method}` ``), so registration is idempotent and belongs wherever a deploy already reconciles the database to the code — which is why seed runs immediately after migrations in every environment ([deploying.md](deploying.md#combine-dbmigrate--dbseed-in-one-invocation)). A pipeline that migrates without seeding leaves Redis holding the previous schedule set, so pair the two commands everywhere they run.

The seed process must reach the jobs Redis; with `enableOfflineQueue: false` an unreachable Redis fails the seed task loudly rather than buffering. Locally, `NODE_ENV=development pnpm psy db:seed` is what makes a schedule exist — development-database work, so only on the user's explicit ask ([console.md](console.md#running-scripts-against-the-development-database)). `db:seed` drops and recreates nothing itself; it runs `db/seed.ts` and nothing else, so whether it is safe against development depends on whether that function is idempotent (as the schedule registration above is) or truncates and re-creates. Under the test default (see [console.md](console.md#node_env-defaults)) `db:seed` skips seeding, and setting `DREAM_SEED_DB_IN_TEST=1` as it suggests still registers nothing, because the seed above then returns at `AppEnv.isTest` — which is also why an unprefixed `db:reset` registers no schedule despite running its seed step.

### Scheduled services are thin orchestrators, not workers

A scheduled method **only enqueues its work and returns**: it calls entry points on backgrounded services that do nothing but `background(...)`, and every query, selection and write runs in those jobs. Work done inside the scheduled call ties the failure of one scheduled job to the failure of all: one throw skips everything after it in that run. The goal is to keep the number of permanently-registered schedulers in the BullMQ "Delayed" queue to a small fixed set — typically just `hourly`, `daily`, and `weekly` — each of which kicks off whatever backgrounded jobs that cadence requires. Three clean schedulers fanning out to dedicated services is the target shape; a sprawling list of per-task schedulers is not.

### A class is either scheduled OR backgrounded — never both

`ApplicationScheduledService` exposes `schedule()` but **not** `background()`. `ApplicationBackgroundedService` exposes `background()` but **not** `schedule()`. They are sibling base classes; a service extends one or the other. This is a hard architectural constraint, not a style choice:

- **A scheduled method cannot enqueue background jobs from within itself.** To fan out, the scheduled (orchestrator) service calls the public entry method of a *separate* backgrounded (worker) service.
- **Import direction is one-way:** the orchestrator imports the worker, never the reverse.

```typescript
// Orchestrator — extends ApplicationScheduledService (has schedule(), no background())
import ReconcileService from '#services/ReconcileService.js'

export default class ScheduledJobs extends ApplicationScheduledService {
  public static async scheduleAllJobs() {
    await this.schedule('0 * * * *', 'hourly')
  }

  public static async hourly() {
    await ReconcileService.reconcileAll()   // delegate to a backgrounded service
  }
}
```

```typescript
// Worker — extends ApplicationBackgroundedService (has background(), no schedule())
export default class ReconcileService extends ApplicationBackgroundedService {
  public static async reconcileAll() {
    for (const config of FORM_CONFIGS) {
      await this.background('_reconcileForm', config.key)  // one job per item
    }
  }
  public static async _reconcileForm(key: string) {
    // ...the actual work
  }
}
```

### Pitfall: `schedule()` keys by class+method only — looping silently drops jobs

`schedule()` registers the BullMQ job scheduler under the id `` `${globalName}:${method}` `` — **the args are not part of the id.** Internally it calls `upsertJobScheduler`, which is create-or-replace. So scheduling the same method more than once with different args does **not** create multiple schedulers; each call overwrites the last, and only the final args survive:

```typescript
// WRONG — registers exactly ONE scheduler (for FORM_CONFIGS[last]); the rest silently never run
for (const config of FORM_CONFIGS) {
  await ScheduledJobs.schedule('0 13 * * *', 'reconcileForm', config.key)
}
```

This fails silently: no error, no warning, the worker boots clean, and you only discover it when N−1 of N jobs never happened in production. To schedule N variants you need either **N distinct `(class, method)` pairs**, or — the idiomatic fix — **one scheduled method registered once that fans out at runtime**:

```typescript
// RIGHT — schedule the cadence method ONCE; the backgrounded service it calls loops at run time
export default class ScheduledJobs extends ApplicationScheduledService {
  public static async scheduleAllJobs() {
    await this.schedule('0 13 * * *', 'daily')
  }

  public static async daily() {
    await ReconcileService.reconcileAll()   // enqueues one _reconcileForm job per config
  }
}
```

### Per-user cadence across time zones: schedule hourly, select by zone, fan out

"Daily" and "weekly" work for guests spread across time zones is not a daily/weekly cron. Register the orchestrator on an **hourly** cron and have each run enqueue a job that selects the guests whose *local* end-of-day (or end-of-week) falls in the current hour, then fans out one backgrounded job per selected guest. Bake the time zone — and any end-of-week preference — into the query so the database efficiently returns just the relevant guest IDs, rather than loading all guests and filtering in code.

```typescript
// Orchestrator — runs every hour; enqueues the work for this hour and returns
import EndOfDayService from '#services/EndOfDayService.js'

export default class ScheduledJobs extends ApplicationScheduledService {
  public static async scheduleAllJobs() {
    await this.schedule('0 * * * *', 'endOfDayFanOut')   // hourly, despite being "daily" work
  }

  public static async endOfDayFanOut() {
    await EndOfDayService.fanOut(DateTime.now())
  }
}
```

```typescript
// Worker — selects matching guests by time zone, enqueues one job each
export default class EndOfDayService extends ApplicationBackgroundedService {
  public static async fanOut(now: DateTime) {
    await this.background('_fanOut', now.toISO())
  }

  public static async _fanOut(nowIso: string) {
    // The query filters by timezone so only guests whose local hour is end-of-day
    // are returned — selecting IDs only, never hydrating full records.
    const timeZones = timeZonesAtLocalHour(DateTime.fromISO(nowIso), END_OF_DAY_HOUR)
    await Guest.where({ timeZone: timeZones }).pluckEach('id', async id => {
      await this.background('_runEndOfDay', id)
    })
  }

  public static async _runEndOfDay(id: string) {
    const guest = await Guest.find(id)
    if (!guest) return
    // ...the per-guest end-of-day work
  }
}
```

End-of-week works the same way, with the guest's chosen end-of-week day folded into the query alongside the time zone, so the single hourly orchestrator covers every guest's preference without a separate scheduler per variant.

### Backgrounded methods run inline in tests

In `NODE_ENV=test` with the default `testInvocation: 'automatic'`, `background(...)` and `backgroundWith(...)` invoke the underlying method immediately and synchronously — the delay is ignored (see the [Testing Workers](#testing-workers) section). A spec that calls either executes the work with no queue flush needed. `schedule(...)` is not inline work: in test as in every other environment it registers a BullMQ job scheduler, so a spec that calls it runs nothing. The flip side: any environment guard inside the method (e.g. `if (serverEnvironment !== 'production') return`) also fires in tests, so a guarded method needs a `force`-style override to be exercised in a spec. Switching to `testInvocation: 'manual'` (see [Manual Mode](#manual-mode)) queues jobs instead of running them inline, requiring an explicit `WorkerTestUtils.work()` to process them.

## Two Configuration Modes

`workersApp.set('background', { ... })` accepts one of two mutually exclusive shapes, and the type system enforces the split:

- **Simple (workstream) mode** — Psychic builds the queues and workers from a workstream description. Selected by omitting `nativeBullMQ`; this is what the boilerplate ships, and what every other configuration example in this file uses. Services route with `backgroundJobConfig.workstream`.
- **Native BullMQ mode** — you hand Psychic raw BullMQ queue and worker options per queue, and it does little beyond constructing them and wiring the job handler. Selected by supplying `nativeBullMQ` — even `nativeBullMQ: {}` selects it. Services route with `queue` and `groupId`.

`pnpm psy sync` generates the routing union from whichever mode is configured, so the mode decides which key a service can use. `priority` is legal in both.

## Named Workstreams

A workstream is a BullMQ queue with its own set of workers. Most apps only need the default workstream, but named workstreams are useful for isolating specific work (e.g., external API calls that need rate limiting).

The workstream's `name` also becomes the `group.id` of that workstream's jobs and workers — a BullMQ Pro surface that open-source BullMQ stores and ignores. The job's priority is unaffected (see [Priority Levels](#priority-levels)).

Configure in `conf/initializers/workers.ts`:

```typescript
workersApp.set('background', {
  defaultWorkstream: {
    workerCount: 1,
    concurrency: 10,
  },

  namedWorkstreams: [
    {
      name: 'Intercom',
      workerCount: 1,  // the default; concurrency defaults to 10
    },
  ],
  // ...
})
```

A named workstream can carry its own `queueConnection` and `workerConnection`. Without them the workstream shares the default connection, and the isolation is only in queue and worker counts.

After adding a named workstream, run `pnpm psy sync` to update types. Then assign services to the workstream via `backgroundJobConfig`:

```typescript
export default class IntercomSyncService extends ApplicationBackgroundedService {
  public static override get backgroundJobConfig(): BackgroundJobConfig<ApplicationBackgroundedService> {
    return { workstream: 'Intercom' }
  }
}
```

### Rate Limiting

A named workstream's `rateLimit` bounds how many of its jobs start per time window:

```typescript
workersApp.set('background', {
  namedWorkstreams: [
    {
      name: 'Twilio',
      workerCount: 1,
      concurrency: 10,
      rateLimit: { max: 20, duration: 1000 },  // 20 jobs/sec
    },
  ],
  // ...
})
```

A job the external service tells to slow down — an HTTP 429 carrying a retry-after — throws `RateLimitedPsychicJob` to pause the whole workstream for that duration without burning a retry attempt:

```typescript
import { RateLimitedPsychicJob } from '@rvoh/psychic-workers/errors'

if (response.status === 429) {
  throw new RateLimitedPsychicJob({
    pauseQueueForSeconds: Number(response.headers.get('retry-after') ?? 1),
  })
}
```

`maxStartedAttempts` bounds how many times one job may cycle through that pause. Set it on the global `defaultBullMQWorkerOptions`; any workstream whose jobs throw the signal wants it.

### Transitional Workstreams

Moving background work to a different Redis instance strands whatever the old one still holds: repoint the app's connections and nothing is attached to work those jobs. `transitionalWorkstreams` describes the legacy topology alongside the current one — the same `defaultWorkstream` / `namedWorkstreams` shape, with its own connections — so Psychic builds queues and workers for both.

```typescript
workersApp.set('background', {
  defaultQueueConnection: bookingRedis,
  defaultWorkerConnection: bookingRedis,
  namedWorkstreams: [{ name: 'BookingReminders' }],

  transitionalWorkstreams: {
    defaultQueueConnection: legacyRedis,
    defaultWorkerConnection: legacyRedis,
    namedWorkstreams: [{ name: 'BookingReminders' }],
  },
})
```

Workers attach to the legacy queues and work them down, while enqueueing reaches only the top-level workstreams. A job scheduler registered on the legacy instance is the exception: it keeps minting occurrences there, so each cron job fires on both instances until `db/seed.ts` [unschedules](#retiring-a-named-workstream) its id ahead of `scheduleAllJobs()`, in the deploy that adds the key. Delete the key once the legacy queues are empty.

### Retiring a Named Workstream

Dropping a `namedWorkstreams` entry and running `pnpm psy sync` regenerates `workstreamNames`, so every service still routing to that workstream becomes a TypeScript error. What the compiler cannot reach is whatever is already queued, and each route leaves it somewhere different:

- **Registration and class removed together.** With no entry, Psychic builds neither the queue nor its workers. A delayed job is only ever promoted by a worker attached to that queue — the keys are per queue, so no other workstream's workers can drain it — and nothing in Psychic reports a queue it no longer builds. Whatever was waiting silently never runs. Right only when the queue's remaining contents are disposable.
- **Class removed, registration kept.** The workers stay attached and keep pulling, so the remaining work surfaces in BullMQ's `failed` set (see [Process-level error semantics](#process-level-error-semantics)) — countable, and attributable to the name you just deleted.
- **Entry moved to `transitionalWorkstreams`.** Queue and workers are still built under the same name, so the backlog keeps draining, while the name is gone from `workstreamNames` and every typed enqueue site is a compile error.

**A workstream carrying scheduled work never drains.** Working an occurrence is what mints the next one, so watching that queue go quiet proves nothing — the scheduler entry has to be removed with `ApplicationScheduledService.unschedule(...)`, whose TSDoc, with `unscheduleId`'s, carries the id-literal workflow that lets the class be deleted in the same deploy. It sweeps every queue the app builds, transitional ones included, but cannot reach a queue that is no longer built — so unschedule while the `namedWorkstreams` entry still exists, or while it sits in `transitionalWorkstreams`. The id contains the method name, so renaming a scheduled method registers a new entry and leaves the old one live and firing.

## Native BullMQ Mode

Native mode is for apps that need to hand BullMQ its own options per queue — a queue's own `defaultJobOptions`, worker options such as `lockDuration`, or BullMQ Pro group settings — which Psychic's workstream shape does not express. Queues are declared by name, and workers are declared separately against those names:

```typescript
workersApp.set('background', {
  defaultQueueConnection: bookingRedis,
  defaultWorkerConnection: !AppEnv.boolean('WORKER_SERVICE') ? undefined : bookingWorkerRedis,

  nativeBullMQ: {
    defaultQueueOptions: {
      defaultJobOptions: { attempts: 20, backoff: { type: 'exponential', delay: 1000 } },
    },
    defaultWorkerCount: 1,
    defaultWorkerOptions: { concurrency: 10 },

    namedQueueOptions: {
      BookingNotifications: {
        queueConnection: notificationsRedis,
        workerConnection: notificationsWorkerRedis,
      },
    },

    namedQueueWorkers: {
      BookingNotifications: { workerCount: 1, concurrency: 10 },
    },
  },
})
```

Run `pnpm psy sync` after changing the queue names, then route a service to one:

```typescript
export default class BookingNotificationService extends ApplicationBackgroundedService {
  public static override get backgroundJobConfig(): BackgroundJobConfig<ApplicationBackgroundedService> {
    return { queue: 'BookingNotifications' }
  }
}
```

Sharp edges specific to this mode:

- **A queue in `namedQueueOptions` with no matching key in `namedQueueWorkers` gets zero workers.** The queue is created and accepts jobs; nothing ever works them. There is no warning and no error — jobs simply accumulate in Redis. Every named queue needs an entry in both maps.
- **A named queue's `defaultJobOptions` replaces the app-wide bag rather than merging with it.** The two option objects are combined with one shallow spread, so a queue that sets `defaultJobOptions: { attempts: 3 }` drops the app-wide `backoff`, `removeOnComplete` and `removeOnFail` entirely. Restate every key you still want.
- **There is no concurrency default here.** Simple mode always writes the workstream's `concurrency` — 10 when the workstream omits it — which is why it overrides `defaultBullMQWorkerOptions`; native mode writes none, so BullMQ's own default applies unless you set it.
- **A missing *queue* connection fails `pnpm psy sync`, not only boot.** Sync connects to background to generate types.

## Automatic Retry

Failed jobs (those that throw an unhandled error) are automatically retried with exponential backoff. The default configuration makes up to 20 attempts over ~6.1 days:

```typescript
defaultBullMQQueueOptions: {
  defaultJobOptions: {
    removeOnComplete: 1000,
    removeOnFail: 20000,
    // 524,288,000 ms (~6.1 days) using "2 ^ (attempts - 1) * delay"
    attempts: 20,
    backoff: {
      type: 'exponential',
      delay: 1000,
    },
  },
},
```

This config is sent directly to BullMQ and can be customized in `conf/initializers/workers.ts`.

**This is why using `find` instead of `findOrFail` matters in background jobs.** If a record has been deleted and the job uses `findOrFail`, the thrown error is retried for ~6 days — every attempt failing, wasting resources. Using `find` and returning early when the record is `null` allows the job to exit cleanly.

A job can also run twice without failing: if a worker's lock lapses, BullMQ re-delivers it while the first execution may still be running ([stalled jobs](https://docs.bullmq.io/guide/workers/stalled-jobs)). It is rare. Guard against it only where repeating the side effect actually costs something — most jobs are fine to repeat.

### App-Owned Retry Budgets

There is no per-service retry budget — `backgroundJobConfig` carries `priority` and a routing key, nothing more. When one job's expected failure is worth retrying, but not twenty attempts over six days (an external service billed per attempt, say), the service owns the budget: the `_` implementation method takes a required `attempt` argument — the public entry method seeds it with `1` — catches its one expected error, and re-enqueues itself with the count incremented while it is under the threshold:

```typescript
export default class PlaceGeocodingService extends ApplicationBackgroundedService {
  public static async geocodePlace(place: Place) {
    await this.background('_geocodePlace', place.id, 1)
  }

  public static async _geocodePlace(placeId: string, attempt: number) {
    const place = await Place.find(placeId)
    if (!place) return

    try {
      await Geocoder.locate(place) // billed per call
    } catch (error) {
      if (!(error instanceof GeocoderUnavailableError)) throw error

      if (attempt < 3) {
        await this.backgroundWith(
          { delay: { minutes: 5 * attempt } },
          '_geocodePlace',
          placeId,
          attempt + 1,
        )
      } else {
        // report the exhausted failure to the app's error-reporting service
      }
    }
  }
}
```

This is the narrow catch [Never Rescue Exceptions Inside Backgrounded Services](#never-rescue-exceptions-inside-backgrounded-services) allows: it matches one expected error type and rethrows everything else, so an unexpected failure still propagates and still gets the full app-wide budget. Because the expected failure ends in a completed job, BullMQ's own retry never engages for it.

## Job Logging

A backgrounded method that declares a final `Job` parameter can use it to log progress:

```typescript
import { Job } from 'bullmq'

export default class CityPlaceSyncService extends ApplicationBackgroundedService {
  public static async syncCityPlaces(city: City) {
    await this.background('_syncCityPlaces', city.id)
  }

  public static async _syncCityPlaces(cityId: string, job: Job) {
    const city = await City.find(cityId)
    if (!city) return

    await job.log(`Starting place sync for city ${cityId}`)
    // ...sync each of the city's places...
    await job.log(`Completed place sync for city ${cityId}`)
  }
}
```

Job logs are accessible through BullMQ dashboards and can be retrieved programmatically.

## Worker Configuration

Worker configuration lives in `conf/initializers/workers.ts`. This is the simple-mode shape a typical app runs:

```typescript
import { PsychicApp } from '@rvoh/psychic'
import { PsychicAppWorkers } from '@rvoh/psychic-workers'
import { Queue, Worker } from 'bullmq'
import { Redis } from 'ioredis'
import AppEnv from '../AppEnv.js'

export default (psy: PsychicApp) => {
  psy.plugin(async () => {
    await PsychicAppWorkers.init(psy, initializeWorkers)
  })
}

function initializeWorkers(workersApp: PsychicAppWorkers) {
  workersApp.set('background', {
    providers: { Queue, Worker },

    defaultBullMQQueueOptions: {
      defaultJobOptions: {
        removeOnComplete: 1000,
        removeOnFail: 20000,
        attempts: 20,
        backoff: { type: 'exponential', delay: 1000 },
      },
    },

    defaultWorkstream: {
      workerCount: 1,
      concurrency: 10,
    },

    namedWorkstreams: [
      // Add named workstreams here as needed
    ],

    // Any instance can push onto the queue
    defaultQueueConnection: new Redis({
      host: AppEnv.string('BG_JOBS_REDIS_HOST', { optional: true }) || 'localhost',
      port: AppEnv.integer('BG_JOBS_REDIS_PORT', { optional: true }) || 6379,
      enableOfflineQueue: false, // fail fast instead of buffering when Redis is down
    }),

    // Only establish the worker connection on instances that process jobs
    defaultWorkerConnection: !AppEnv.boolean('WORKER_SERVICE')
      ? undefined
      : new Redis({
          host: AppEnv.string('BG_JOBS_REDIS_HOST', { optional: true }) || 'localhost',
          port: AppEnv.integer('BG_JOBS_REDIS_PORT', { optional: true }) || 6379,
          maxRetriesPerRequest: null,
        }),
  })

  workersApp.on('workers:shutdown', () => {
    // Add cleanup logic here
  })
}
```

`defaultBullMQWorkerOptions` — the worker-side counterpart to `defaultBullMQQueueOptions` — also belongs in this block, but in simple mode a `concurrency` placed inside it is always overwritten by the workstream's own value.

The two worker options:

- **`workerCount`** is how many BullMQ `Worker` objects this process builds. Each one opens its own blocking Redis connection, and all of them share the process's event loop.
- **`concurrency`** is how many fetched jobs a single `Worker` runs at once.

Their product bounds one workstream's jobs in flight; a worker process runs every workstream it builds, so size the sum against the database pool. CPU parallelism comes from running more worker processes.

### Choosing a Redis for jobs

A job lives only in Redis until a worker finishes it, so the jobs Redis must keep every write it acknowledges. Recommend a Redis-compatible store that persists each write before acknowledging it, such as Amazon MemoryDB: it stores each successful write in a Multi-AZ transaction log before replying, and acknowledged writes survive a primary failover. Choose its Valkey engine, which meets Psychic's Redis 7.2.0 floor. On a conventional Redis or Valkey, the default AOF setting `appendfsync everysec` can lose up to the last second of acknowledged writes on a crash, and on any fsync setting a failover to an asynchronous replica loses writes that had not replicated. Each lost write is a job whose `queue.add()` resolved but that never runs, or a finished job that runs again.

MemoryDB runs in cluster mode, so build both `defaultQueueConnection` and `defaultWorkerConnection` as an ioredis `Cluster`, as the scaffold's production branch in `conf/initializers/workers.ts` does. Psychic hash-tags queue names only for a `Cluster`; a standalone `new Redis` like the examples on this page fails BullMQ's multi-key commands against MemoryDB with `CROSSSLOT`, so jobs can be neither enqueued nor processed.

### Redis TLS

Pass `tls: {}` (or a full `tls.ConnectionOptions` object) to the `ioredis` constructor in both `defaultQueueConnection` and `defaultWorkerConnection` to opt into TLS:

```typescript
new Redis({
  host: AppEnv.string('BG_JOBS_REDIS_HOST'),
  port: AppEnv.integer('BG_JOBS_REDIS_PORT'),
  tls: {},
})
```

See the ioredis README and Node's `tls.connect` docs for the option shape and the connection-trust defaults.

### Retry and failure handling

The boilerplate `defaultJobOptions` ships `attempts: 20` with exponential `backoff` and `removeOnFail: 20000`. BullMQ's `failed` set is the dead-letter queue; the boilerplate defaults are the canonical retry-and-DLQ pattern. See the BullMQ docs for `QueueEvents` and bespoke DLQ patterns beyond this default.

### Process-level error semantics

`background.work()` installs the worker process's `uncaughtException` and `unhandledRejection` handlers itself: each logs at error level, runs a bounded (~15s) graceful shutdown — `workers:shutdown` hooks → close DB connections → close workers → quit Redis — then `process.exit(1)` so an orchestrator restarts the process. `SIGTERM`/`SIGINT` go through the same bounded shutdown, exiting `0` on a clean stop and `1` on a failed or timed-out one. Consequences:

- **Do not add your own `process.on('uncaughtException' | 'unhandledRejection')` in the worker entry point** — a second exiting handler races the framework's. This asymmetry with the web and ws entry points (which *do* install their own) is deliberate; don't "fix" it.
- **`workers:shutdown` is the only lifecycle hook** — there is no `job:failed`/`workers:error` hook, by design (thin wrapper over BullMQ). Wire job-failure observability directly on the BullMQ objects after `background.work()` creates them: `background.workers.forEach(w => w.on('failed' | 'error' | 'stalled', …))` and `background.queues.forEach(q => q.on('error', …))`. To feed a fatal-error pipeline (Sentry/Datadog), read from logging or the orchestrator's restart signal — there is no fatal-error hook.
- **A job whose class no longer resolves by global name fails loud** with a typed `NoClassForSpecifiedGlobalName` (exported from the package's errors module), landing in BullMQ's `failed` set — the designed signal to clean up a stale repeating scheduler after renaming or removing a backgroundable class. (A model-instance job whose record was legitimately deleted still completes quietly.)

**Redis is a trust boundary equal to the app process.** Dispatch reads `{ globalName, method, args }` off the job payload and invokes the resolved class method with no allow-list — anyone who can write to the jobs Redis can run any registered method with full app privileges. Never route request input into a `globalName`/`method` position, and lock down Redis access accordingly.

## Inspecting Queues Outside a Booted Server

`background.connect()` is wired to the `server:init:after-routes` hook. In a `pnpm console` session, a one-off script, or any other process that initializes the Psychic app without starting the server, nothing has connected, so `background.queues` is an empty array — no error, no warning, and an inspection or maintenance script reports success having done nothing.

Connect explicitly first. `connect()` defaults to `activateWorkers: false`, so it opens the producer connections and builds the `Queue` objects without making the process a worker:

```typescript
import { background } from '@rvoh/psychic-workers'

background.connect()

for (const queue of background.queues) {
  console.log(queue.name, await queue.getJobCounts())
}
```

This is about reading `background.queues`; enqueueing and scheduling connect on their own.

Read the queue name off the `Queue` object, as above, rather than hardcoding it or deriving it from `Background.defaultQueueName`.

## Testing Workers

### Default: Immediate Invocation

By default, backgrounded methods execute immediately and synchronously in tests — no Redis or worker infrastructure needed:

```typescript
// This runs the method immediately in tests
await IntercomSyncService.syncHost(host)
```

The whole `delay` is ignored, `jobId` included, so a [debounced](#debounce-with-jobid) method runs once per call: a spec that calls it twice and expects one run fails. Spec the debounce by asserting what reaches `backgroundWith`:

```typescript
it('debounces the sync per host', async () => {
  const spy = vi.spyOn(IntercomSyncService, 'backgroundWith').mockResolvedValue(undefined)

  await IntercomSyncService.syncHost(host)

  expect(spy).toHaveBeenCalledWith(
    { delay: { minutes: 2, jobId: `intercom-sync-host-${host.id}` } },
    '_syncHost',
    host.id
  )
})
```

Only a spec of the collapsing itself needs manual mode, with a running Redis and `WorkerTestUtils.workScheduled()` to run the delayed job.

### Manual Mode

For tests that need to verify queuing behavior or test timing, switch to manual invocation:

```typescript
import { PsychicAppWorkers } from '@rvoh/psychic-workers'
import { WorkerTestUtils } from '@rvoh/psychic-workers/utils'

beforeEach(async () => {
  PsychicAppWorkers.getOrFail().set('testInvocation', 'manual')
  await WorkerTestUtils.clean()
})

afterEach(async () => {
  PsychicAppWorkers.getOrFail().set('testInvocation', 'automatic')
})

it('processes the job', async () => {
  await IntercomSyncService.syncHost(host)  // Queued only, not executed

  await WorkerTestUtils.workScheduled()     // Run the delayed job; work() runs only undelayed ones

  // Assert on side effects after jobs have run
})
```

### Test Utilities

```typescript
import { WorkerTestUtils } from '@rvoh/psychic-workers/utils'

await WorkerTestUtils.clean()                          // Reset all queues between test runs
await WorkerTestUtils.work()                           // Work off all queued jobs
await WorkerTestUtils.workScheduled()                  // Run all delayed/scheduled jobs now
await WorkerTestUtils.workScheduled({ for: Host })     // Run delayed jobs for a specific class
await WorkerTestUtils.workScheduled({ queue: 'cool' }) // Run delayed jobs for a specific queue
```

## Plugin Registration

`conf/app.ts` calls `psy.load('initializers', …)`, which auto-loads `conf/initializers/workers.ts`; that file's default export registers the plugin via `psy.plugin()` (see [Worker Configuration](#worker-configuration)). `initializePsychicApp` needs no workers wiring.
