# Testing Dream & Psychic Applications - Detailed Reference

## Overview

Specs use **Vitest** with real database records (not mocks). We practice **BDD, not TDD** - focus expectations on outcomes, not implementation. For code added independently of a generator, always write a failing spec first, then implement. Generated code is the only exception (generators create scaffolding for specs and implementation simultaneously).

### Every bug is a missing spec

The prevalent practice is to ship the fix and add a test afterwards, if at all. Psychic rejects it: the bug is itself evidence that an automated spec was missing, and the harness — a `cleanTestDb` `beforeEach`, per-worker test databases, a generated factory for every model — exists precisely so that writing the missing spec first costs almost nothing. This is the operational corollary to [SKILL.md Rule #9](SKILL.md) (BDD approach) for bugs discovered after the fact. When you discover a bug — in QA, in production logs, during an audit, by hand-testing a flow — **write the regression spec before committing the fix.**

The missing spec is a missing case in the spec of the module that owns the broken rule: add an `it`, or a row to its table. If a cancelled `Booking` still gets a reminder and `BookingReminderService` decides who is reminded, the case goes in that service's spec, not `BookingsController`'s. The case belongs to a caller's spec only when the owner was right and the caller failed to use it.

This applies even when:

- The bug is "obvious in hindsight" once you see the offending code.
- The fix is a one-line change that "couldn't possibly regress."
- The owner's spec already exercises the component — it lacks this case, so add the case there rather than a spec beside it.
- You're in the middle of an audit and finding several bugs at once — each one is its own missing case; don't let them blur together.

Spec **before** committing the fix, not "later": once the fix is committed, the urgency evaporates and the gap stays open.

**Test a rule once, at its owner.** A caller's spec asserts that it uses the owner, not the owner's rule again ([Testing Principle 3](#testing-principles) is the controller case). An `it.each` row earns its place with a different outcome or input class the contract handles (falsy versus truthy, empty versus non-empty), whether or not today's code branches on it; rows interchangeable within a class are one test, while a boundary row that flips the outcome counts. Keep every row of a table built from production values (a generated `BookingStatusesEnumValues`, or values filtered by the code's own predicate), which covers a new value automatically, and of a hostile-input table, each row a different forged input through one filter.

**Practical patterns:**

- **Front-end bugs that round-trip data through the API:** the regression spec should assert both the UI state *and* the DB state — mirror the feature-spec pattern in the project's `CLAUDE.md`. That database assertion is the feature spec's design, not a restatement.
- **Moving a rule moves its tests.** When a fix moves a rule to a new owner — e.g., consolidating duplicated logic into a `datetime.ts` helper for timezone round-trips — give the new owner a fast unit spec, and in the same change delete or retarget the specs that asserted the rule at its old home.
- **When a render-timing flake blocks the integration spec**, write the unit spec for the helper anyway — it locks in the fix at the layer that produced the bug. Document the flake as a follow-up; don't let the flake block the regression-spec discipline.
- **Don't paper over a flaky existing spec by skipping it.** If an `it.skip` is the only thing standing between you and committing, the spec is now an unfinished item — record it explicitly as a follow-up rather than letting `it.skip` rot in the file.

## Test Types

- **Unit specs**: Model logic, controller responses (`spec/unit/`)
- **Feature specs**: End-to-end browser specs (`spec/features/`)
- **Factories**: Test data creation (`spec/factories/`)

## Running Tests

```bash
pnpm uspec                                    # All unit specs
pnpm uspec spec/unit/models/Place.spec.ts    # Single file
pnpm fspec                                    # Feature specs (headless)
pnpm fspec:visible                            # Feature specs (visible browser)
```

**Always run migrations before specs.** After generating a resource or migration, run `pnpm psy db:migrate` before `pnpm uspec` or `pnpm fspec`. The integrity check will fail with "Migrations need to be run on default database" if migrations are pending.

**Never run `uspec` and `fspec` at the same time.** Each spec worker claims its own database from a test-database pool sized for one suite's workers, so two suites at once can exhaust it. It is fine to pass multiple file patterns to a single `pnpm uspec` or `pnpm fspec` invocation.

**With several database connections, tell their test databases apart with a word, never a trailing number**: `bearbnb_test` and `bearbnb_reporting_test`, not `bearbnb_test_2`. Migrating a connection recreates its pool as numbered copies of its test database (`bearbnb_test_2` and up), silently dropping any database that already has one of those names.

**Spec files share one process and run in shuffled order**, so process-wide state a spec leaves behind fails whichever file runs next. Stub env and globals, spy, and turn on fake timers only in `beforeEach` or the example, never in `beforeAll` or at a file's top level; those are undone around every example once the spec setup has the `afterEach` in [Stubbing environment values in specs](#stubbing-environment-values-in-specs). Leave other process-wide state, such as module-level variables, alone or put it back.

**Path filters match by prefix, not by directory.** vitest's positional path filters (including `pnpm fspec <path>`) match by prefix/substring against file paths, not real path-scoping — `pnpm fspec spec/features/host` also runs a sibling directory like `spec/features/host-verification/` (prefix collision). Check the reported file count rather than assuming a filter scoped the run to what its path implies.

**Feature spec server management:** `pnpm fspec` automatically starts AND stops the frontend servers (client, admin, internal). Do NOT manually start them before running fspec — that will cause fspec to fail because it can't bind the ports.

**Run specific specs within a file** using `.only` or `.skip`:
```typescript
it.only('returns the index of Places', async () => { ... })  // Run only this
it.skip('returns the index of Places', async () => { ... })  // Skip this
// Also works on describe and context blocks
```

## Factory Pattern

Factories create real database records with sensible defaults:

```typescript
// spec/factories/PlaceFactory.ts
import Place from '#models/Place.js'
import { UpdateableProperties } from '@rvoh/dream/types'

let counter = 0

export default async function createPlace(attrs: UpdateableProperties<Place> = {}) {
  return await Place.create({
    name: `Place name ${++counter}`,
    style: 'cottage',
    sleeps: 1,
    ...attrs,
  })
}
```

Factory conventions:
- Export a default async function named `create{ModelName}`
- Accept optional `attrs` with `UpdateableProperties<Model>` type
- Use counter for unique values
- Provide sensible defaults for all required fields
- Accept overrides via spread

Factories are for records that exist; use `Model.new()` when the spec's subject is an instance that deliberately has no row behind it — validation state before a save, or an identifier with no account.

**Reused-enum placeholder.** When a model column reuses an existing enum (shorthand `name:enum:enum_type_name`, no inline values), the generator can't see the enum's values and emits a TS-rejecting `'TODO'` placeholder paired with a comment hint:

```typescript
// TODO: replace with a value from the `place_styles` enum
preferredStyle: 'TODO',

// Array form
// TODO: replace with a value from the `bed_types` enum
preferredBedTypes: ['TODO'],
```

`'TODO'` is not in the enum's literal union, so `pnpm build:spec` fails fast at the factory until the placeholder is replaced — preferable to a runtime NOT NULL / enum-mismatch surprise the first time the factory runs. The declare-with-values shorthand (`name:enum:type:val1,val2`) emits the first listed value instead.

### Factories with Associations

```typescript
// spec/factories/HostPlaceFactory.ts
import HostPlace from '#models/HostPlace.js'
import createHost from './HostFactory.js'
import createPlace from './PlaceFactory.js'
import { UpdateableProperties } from '@rvoh/dream/types'

export default async function createHostPlace(
  attrs: UpdateableProperties<HostPlace> = {}
) {
  return await HostPlace.create({
    host: attrs.host ?? (await createHost()),
    place: attrs.place ?? (await createPlace()),
    ...attrs,
  })
}
```

### STI Factories

```typescript
// spec/factories/Room/BedroomFactory.ts
import Bedroom from '#models/Room/Bedroom.js'
import createPlace from '../PlaceFactory.js'
import { UpdateableProperties } from '@rvoh/dream/types'

export default async function createBedroom(
  attrs: UpdateableProperties<Bedroom> = {}
) {
  return await Bedroom.create({
    place: attrs.place ?? (await createPlace()),
    bedTypes: ['queen'],
    ...attrs,
  })
}
```

### Factories for AfterCreate Auto-Created Associations

When a model's AfterCreate hook automatically creates an associated record (e.g., User auto-creates Guest), the factory for the associated model should return the auto-created record, NOT create a duplicate:

```typescript
// BAD — creates a duplicate Guest, may violate unique constraint on userId
export default async function createGuest(attrs: UpdateableProperties<Guest> = {}) {
  return await Guest.create({ user: await createUser(), ...attrs })
}

// GOOD — returns the Guest auto-created by User's AfterCreate hook
export default async function createGuest(attrs: UpdateableProperties<Guest> = {}) {
  const user = attrs.user ?? (await createUser())
  const guest = await Guest.findBy({ userId: user.id })
  if (!guest) throw new Error(`Guest not found for userId ${user.id}`)
  return guest
}
```

### Factories for Models with Side-Effect Hooks

When a model's AfterCreate hook creates side-effect records that aren't a single auto-associated child (e.g., Place auto-creates default rooms, default photos, default amenities — multiple records), the factory should pass `skipHooks: true` so test data stays minimal and predictable:

```typescript
// PlaceFactory — skipHooks bypasses every Place hook, before and after, including the AfterCreate that auto-seeds rooms.
// Specs that want to verify the auto-seed flow should call Place.create() directly.
export default async function createPlace(attrs: UpdateableProperties<Place> = {}) {
  return await Place.create(
    {
      host: attrs.host ?? (await createHost()),
      name: 'Test Place',
      ...attrs,
    },
    { skipHooks: true },
  )
}
```

**Why:** if the factory fires the hook, every spec that creates a Place gets the auto-seeded rooms. Index queries, count assertions, and isolation specs break in confusing ways. `skipHooks` skips every hook on the save, so a `BeforeSave` that fills or normalizes a column is skipped too. Specs that need the full hook flow call `Model.create()` directly without `skipHooks`.

**Test the hook itself in the model spec.** Have explicit specs for both paths:

```typescript
it('auto-seeds default rooms', async () => {
  const place = await Place.create({ host: await createHost(), name: 'Test' })
  const rooms = await place.associationQuery('rooms').all()
  expect(rooms.length).toBeGreaterThan(0)
})

it('does NOT auto-seed when skipHooks is true', async () => {
  const place = await Place.create({ host: await createHost(), name: 'Test' }, { skipHooks: true })
  const rooms = await place.associationQuery('rooms').all()
  expect(rooms).toEqual([])
})
```

**When to use which pattern:**
- **Return the auto-created record** when the hook creates a single 1:1 child with a unique constraint (e.g., User → Guest). Calling the factory directly would violate the constraint.
- **Bypass with `skipHooks`** when the hook creates multiple side-effect records that pollute test data and aren't usually needed by every spec.

## Model Specs

```typescript
import HostPlace from '#models/HostPlace.js'
import Place from '#models/Place.js'
import { CalendarDate } from '@rvoh/dream'
import createHost from '#spec/factories/HostFactory.js'
import createHostPlace from '#spec/factories/HostPlaceFactory.js'
import createPlace from '#spec/factories/PlaceFactory.js'
import createBedroom from '#spec/factories/Room/BedroomFactory.js'
import createKitchen from '#spec/factories/Room/KitchenFactory.js'

describe('Place', () => {
  // Test associations
  describe('associations', () => {
    it('has many hosts through hostPlaces', async () => {
      const host = await createHost()
      const place = await createPlace()
      await createHostPlace({ host, place })

      expect(await place.associationQuery('hosts').all()).toMatchDreamModels([host])
    })

    it('has many rooms', async () => {
      const place = await createPlace()
      const bedroom = await createBedroom({ place })
      const kitchen = await createKitchen({ place })

      const rooms = await place.associationQuery('rooms').all()
      expect(rooms).toMatchDreamModels([bedroom, kitchen])
    })
  })

  // Test hooks
  describe('hooks', () => {
    context('upon creation', () => {
      it('creates default LocalizedText', async () => {
        const place = await Place.create({ host: await createHost(), name: 'Test', style: 'cottage' })
        const text = await place.associationQuery('localizedTexts').firstOrFail()
        expect(text.locale).toEqual('en-US')
        expect(text.title).toEqual('My cottage')
      })
    })
  })

  // Test soft deletes
  describe('soft delete', () => {
    it('soft deletes and cascades to dependents', async () => {
      const place = await createPlace()
      const hostPlace = await createHostPlace({ place })
      const room = await createBedroom({ place })

      await place.destroy()

      // Soft deleted - hidden from default queries
      expect(await Place.where({ id: place.id }).exists()).toBe(false)
      // Still in database
      expect(await Place.removeDefaultScope('dream:SoftDelete').where({ id: place.id }).exists()).toBe(true)

      // Cascaded to dependents
      expect(await HostPlace.where({ id: hostPlace.id }).exists()).toBe(false)
    })
  })

  // Test validations
  describe('validations', () => {
    it('requires name', async () => {
      const place = Place.new({ style: 'cottage', sleeps: 1 })
      expect(place.isInvalid).toBe(true)
      expect(place.errors.name).toBeDefined()
    })

    it('validates sleeps is positive', async () => {
      const place = Place.new({ name: 'Test', style: 'cottage', sleeps: -1 })
      expect(place.isInvalid).toBe(true)
      expect(place.errors.sleeps).toBeDefined()
    })
  })

  // Test scopes
  describe('scopes', () => {
    it('.active returns only active places', async () => {
      const active = await createPlace({ status: 'active' })
      const inactive = await createPlace({ status: 'inactive' })

      const results = await Place.scope('active').all()
      expect(results).toMatchDreamModels([active])
    })
  })

  // Test virtual attributes
  describe('#age', () => {
    it('computes age from yearBuilt', async () => {
      const place = await createPlace({ yearBuilt: 1990 })
      const reloaded = await Place.findOrFail(place.id)
      expect(reloaded.age).toEqual(CalendarDate.today().year - 1990)
    })
  })
})
```

A `{ lock: true }` guarded write needs a spec that fails when `lock` is removed; see [locking.md — Testing a guarded write](locking.md#testing-a-guarded-write).

## Controller Specs

Controller specs use `OpenapiSpecRequest` for type-safe HTTP testing:

```typescript
import Host from '#models/Host.js'
import Place from '#models/Place.js'
import User from '#models/User.js'
import createHost from '#spec/factories/HostFactory.js'
import createHostPlace from '#spec/factories/HostPlaceFactory.js'
import createPlace from '#spec/factories/PlaceFactory.js'
import createUser from '#spec/factories/UserFactory.js'
import { session, SpecRequestType } from '#spec/unit/helpers/authentication.js'

describe('V1/Host/PlacesController', () => {
  let request: SpecRequestType
  let user: User
  let host: Host

  beforeEach(async () => {
    user = await createUser()
    host = await createHost({ user })
    request = await session(user)
  })

  describe('GET /v1/host/places', () => {
    it('returns paginated places for this host', async () => {
      const place = await createPlace()
      await createHostPlace({ host, place })

      const { body } = await request.get('/v1/host/places', 200)
      expect(body.results).toEqual([
        expect.objectContaining({ id: place.id, name: place.name }),
      ])
    })

    context('places created by another host', () => {
      it('are omitted', async () => {
        const otherHost = await createHost()
        const otherPlace = await createPlace()
        await createHostPlace({ host: otherHost, place: otherPlace })

        const { body } = await request.get('/v1/host/places', 200)
        expect(body.results).toEqual([])
      })
    })
  })

  describe('GET /v1/host/places/{id}', () => {
    it('returns the place', async () => {
      const place = await createPlace()
      await createHostPlace({ host, place })

      const { body } = await request.get('/v1/host/places/{id}', 200, { id: place.id })
      expect(body.id).toEqual(place.id)
      expect(body.name).toEqual(place.name)
    })

    context('a Place belonging to another Host', () => {
      it('is not found', async () => {
        const otherPlace = await createPlace()
        await createHostPlace({ place: otherPlace })

        await request.get('/v1/host/places/{id}', 404, { id: otherPlace.id })
      })
    })
  })

  describe('POST /v1/host/places', () => {
    it('creates a Place', async () => {
      const { body } = await request.post('/v1/host/places', 201, {
        data: { name: 'Cozy Cabin', style: 'cabin', sleeps: 4 },
      })

      const place = await host.associationQuery('places').firstOrFail()
      expect(place.name).toEqual('Cozy Cabin')
      expect(place.style).toEqual('cabin')
      expect(place.sleeps).toEqual(4)
      expect(body).toEqual(expect.objectContaining({ id: place.id }))
    })

    context('with invalid params', () => {
      it('returns 400', async () => {
        await request.post('/v1/host/places', 400, {
          data: { style: 'cabin', sleeps: 4 },  // Missing required 'name'
        })
      })
    })
  })

  describe('PATCH /v1/host/places/{id}', () => {
    it('updates the place', async () => {
      const place = await createPlace()
      await createHostPlace({ host, place })

      await request.patch('/v1/host/places/{id}', 204, {
        id: place.id,
        data: { name: 'Updated Name' },
      })

      await place.reload()
      expect(place.name).toEqual('Updated Name')
    })
  })

  describe('DELETE /v1/host/places/{id}', () => {
    it('soft deletes the place', async () => {
      const place = await createPlace()
      await createHostPlace({ host, place })

      await request.delete('/v1/host/places/{id}', 204, { id: place.id })

      expect(await Place.where({ id: place.id }).exists()).toBe(false)
    })
  })
})
```

### Request and response types come from the `tests` spec

The `request` returned by `session(...)` is an `OpenapiSpecRequest` parameterized by the `tests` spec's generated `paths` types. Because of that, the URI string literal and HTTP method you pass select the endpoint from the spec, and the call is typed on every side:

- path params (keys matching the `{id}` placeholders), the request body (`RequestBody<'post', '/v1/host/places'>`), and query params (`RequestQuery<...>`) are typed to what the endpoint accepts;
- the response `body` is typed to what the endpoint returns for the status you assert.

`RequestBody` / `RequestQuery` are exposed from the generated `spec/unit/helpers/authentication.ts`. Pass the URI as a literal with `{placeholder}` params, not an interpolated string, so it can index the spec.

This keeps the spec and the API contract from drifting apart silently: change an endpoint's params or response shape, run `pnpm psy sync`, and a spec that sends a value of the wrong type, asserts a status the endpoint no longer declares, or reads a field it no longer returns stops compiling under `pnpm build:spec`. For example, an out-of-enum value fails the type-check:

```typescript
await request.post('/v1/host/places', 201, {
  data: { name: 'Cozy Cabin', style: 'not_a_real_style', sleeps: 4 },
  //                           ^ TS error: not assignable to the style enum union from the spec
})
```

The status argument is typed the same way, so an error status the action answers by hand — a `422` from `this.unprocessableContent(...)` — has to be added to the action's `@OpenAPI` `responses` (or conf `defaults.responses`) and picked up by `pnpm psy sync` before a spec can assert it; declare only error statuses there, since a `200`/`201`/`204` in `responses` suppresses the serializer-derived success response.

The types resolve against the `tests` spec because every surface includes `'tests'` in its `openapiNames`; see [openapi.md](openapi.md#the-tests-spec). Any `openapiNames` override you write must keep `'tests'` in the list — an endpoint left out of the tests spec has no generated types, so its controller spec can't type-check (see [controllers.md](controllers.md#opting-controllers-into-an-openapi-namespace)).

### Generate resourceful controllers first

`pnpm psy g:resource` generates the controller spec already wired up this way — the typed `session` request, `RequestBody<...>` bodies, and per-action blocks with status-code generics. A bare controller generator emits only a placeholder spec (`it.todo(...)`) with none of the typing.

So build resourceful controllers before non-resourceful ones. It seeds the codebase with the correct, fully-typed pattern, which both people and agents then mimic when hand-writing the specs a bare controller leaves as a stub. See [generators.md](generators.md).

### Query parameters in spec requests

**Query parameters nest under `query: {...}`; path parameters are direct keys.** The third argument to `request.get/post/patch/delete` carries everything the request needs beyond URL and expected status: path params as top-level keys (matching the `{name}` placeholders in the URI), and query-string params under a `query` key. A flat `{ search: 'Alice' }` is never sent: only keys matching the URI's `{placeholders}` fill the path, and only `query` becomes the query string.

```typescript
// Path param only
await request.get('/v1/host/places/{id}', 200, { id: place.id })

// Query params only
await request.get('/v1/host/places', 200, { query: { search: 'Cabin', minSleeps: 4 } })

// Both — path params at top level, query params under `query`
await request.get('/v1/host/places/{placeId}/rooms', 200, {
  placeId: place.id,
  query: { type: 'Bedroom' },
})
```

The shape is enforced by the OpenAPI-derived types: query-param keys come from the action's `@OpenAPI({ query: { ... } })` declaration, so a misspelled key is a TS error when it is the object's only key; next to a correctly spelled key it type-checks.

### Transaction-callback type for helper methods

For helper methods called inside a `.transaction(...)` callback, type the txn parameter as `DreamTransaction<Dream>` (imported from `@rvoh/dream`). Hooks take it as `DreamTransaction<Dream> | null` (see [models.md — After Hooks](models.md)); see also [models.md — Transactions](models.md#transactions). Don't reach for `Parameters<Parameters<typeof ApplicationModel.transaction>[0]>[0]` gymnastics.

## Authentication Helper

```typescript
// spec/unit/helpers/authentication.ts
import AppEnv from '#conf/AppEnv.js'
import { Dream } from '@rvoh/dream'
import { Encrypt } from '@rvoh/dream/utils'
import { PsychicServer } from '@rvoh/psychic'
import { OpenapiRequestBody, OpenapiRequestQuery, OpenapiSpecRequest } from '@rvoh/psychic-spec-helpers'

type OpenapiPaths = import('#src/types/openapi/tests.openapi.js').paths

export type SpecRequestType = Awaited<ReturnType<typeof session>>

export type RequestBody<HttpMethod extends 'get' | 'post' | 'patch' | 'delete', Uri> = OpenapiRequestBody<
  OpenapiPaths,
  HttpMethod,
  Uri
>

export type RequestQuery<HttpMethod extends 'get' | 'post' | 'patch' | 'delete', Uri> = OpenapiRequestQuery<
  OpenapiPaths,
  HttpMethod,
  Uri
>

function testToken(user: Dream): string {
  // encrypt the object itself: resolveCurrentUser reads userId from what decrypt returns
  return Encrypt.encrypt(
    { userId: user.primaryKeyValue() as string },
    { algorithm: 'aes-256-gcm', key: AppEnv.string('APP_ENCRYPTION_KEY') },
  )
}

export async function session(user: Dream) {
  const request = new OpenapiSpecRequest<OpenapiPaths>()
  await request.init(PsychicServer)
  const bearerToken = testToken(user)
  return request.setDefaultHeaders({ Authorization: `Bearer ${bearerToken}` })
}
```

### Negative specs: the principal still needs its auth role row

A negative controller spec that expects a `403`/`404` from an **ownership** check (e.g. "host A cannot update host B's place") must still give the current principal whatever role row the auth layer requires — a `Host` record, a membership row, etc. If the principal lacks that role, the auth `BeforeAction` returns `403` *before* the controller's ownership lookup ever runs. The spec goes green, but for the wrong reason: it's asserting "no host role → 403", not the "wrong owner → 403" it claims to exercise. The ownership branch is never executed and silently loses coverage.

Set up the negative spec so the principal is fully authenticated and authorized *as far as the auth layer is concerned*, and only the ownership relationship is wrong. A quick check: the same request with the *correct* owner should return success in a sibling positive spec using identical role setup — if it doesn't, your negative spec is tripping the auth gate, not the ownership gate.

## Key Test Matchers

```typescript
// Dream model matching
expect(result).toMatchDreamModels([bedroom, kitchen])  // Same class + primary key per model, order-insensitive
expect(result).toMatchDreamModel(bedroom)              // Single model

// Date/time values: toEqualCalendarDate, toEqualClockTime, toEqualClockTimeTz, toEqualDateTime
expect(booking.startsOn).toEqualCalendarDate(startsOn)

// Standard vitest matchers
expect(body).toEqual(expect.objectContaining({ id: place.id }))
expect(body.results).toHaveLength(1)
expect(place.name).toEqual('Expected Name')
```

`toMatchDreamModels` sorts both the received and the expected list by each model's comparison key, then requires every pair to have the same class and primary key, so the assertion passes regardless of the order the query returned the rows in. That is exactly what you want for a query whose order you don't control — `expect(rooms).toMatchDreamModels([bedroom, kitchen])` holds whether the rows come back `[bedroom, kitchen]` or `[kitchen, bedroom]`. Duplicates count: `[bedroom, bedroom]` does not match `[bedroom, kitchen]`.

Do **not** reach for an order-sensitive assertion (`toEqual`, indexing `results[0]`, `.map(r => r.id)` against a fixed list) on a query that declares no order. A Dream query without an `order` — `.all()`, an unordered `associationQuery(...).all()`, a `pluck` — carries no SQL `ORDER BY`, so Postgres may return the rows in any order; the row sequence you happen to observe is not a guarantee and an assertion that depends on it is a latent flake. When order is part of what you're testing, make it explicit in the query — `.order({ name: 'asc' })`, an association `order` option, or sorting the results before the assertion — and only then assert the sequence.

Compare a date/time value with the matcher for its class, never `toEqual`, which can fail on equal values because it compares private fields. Saving or comparing a `CalendarDate`, `ClockTime`, or `ClockTimeTz` caches a string on that instance, so the reloaded value no longer deep-equals the one you saved; the failure says "Compared values serialize to the same structure". For a `DateTime`, `toEqual` also compares the zone, and a reloaded one is always UTC; `toEqualDateTime` compares the instant. `toEqualClockTimeTz` compares the offset, and a reloaded value is UTC too, so convert the expected one: `toEqualClockTimeTz(callWindowStart.setZone('UTC'))`.

## Feature Spec Matchers

Feature specs use assertion-style matchers from `@rvoh/psychic-spec-helpers` on the globally provided `page` object. All matchers are async and used with `await expect(page)`.

### Action Matchers

These attempt an action and fail the spec if the target element isn't found:

```typescript
await expect(page).toClick('Submit')              // Click element with text
await expect(page).toClickButton('Save Changes')  // Click a <button> with text
await expect(page).toClickLink('View Details')     // Click an <a> tag with text
await expect(page).toClickSelector('.submit-btn')  // Click element by CSS selector
await expect(page).toFill('#email', 'a@b.com')    // Fill a text field
await expect(page).toSelect('#country', 'us')     // Select an option from a dropdown
await expect(page).toCheck('Terms of Service')     // Check a checkbox, radio or switch (native or ARIA/Radix)
await expect(page).toUncheck('Send newsletter')    // Uncheck a checkbox or switch (native or ARIA/Radix)
```

### Expectation Matchers

These assert on the current state of the page:

```typescript
await expect(page).toMatchTextContent('Welcome back')      // Page shows text
await expect(page).toNotMatchTextContent('Error')           // Page does not show text
await expect(page).toHaveSelector('.success-banner')        // Page has CSS selector
await expect(page).toNotHaveSelector('.error-message')      // Page does not have selector
await expect(page).toHavePath('/dashboard')                 // Current path matches
await expect(page).toHaveUrl('https://example.com/dash')   // Current full URL matches
await expect(page).toHaveLink('Documentation')              // Page has a link with text
await expect(page).toHaveChecked('Remember me')             // Checkbox, radio or switch (native or ARIA/Radix) is checked
await expect(page).toHaveUnchecked('Opt out')               // Checkbox, radio or switch (native or ARIA/Radix) is unchecked
await expect(page).toHaveValue('#name', 'Cozy Cabin')       // Visible field's value equals a string or matches a RegExp
await expect(page).toNotHaveValue('#name', /cabin/i)        // Visible field's value neither equals nor matches
await expect(page).toHaveSelected('#style', 'cabin')        // Option with value 'cabin' is selected
await expect(page).toHaveUnselected('#style', 'tent')       // Option with value 'tent' is not selected
```

### What the text matchers actually read

`toMatchTextContent` / `toNotMatchTextContent` assert on what the page **renders**, not its DOM source. They collect each element's `innerText` and each displayed `input`/`textarea` value, joined with spaces, so they see CSS `text-transform` and skip CSS-hidden content (`display: none`, `visibility: hidden`) and `<select>` menus; `opacity: 0` and offscreen text still match. Two consequences:

**Default to a case-insensitive regex for text content.** A label whose source is `5 out of 5` but is rendered with an `uppercase` class matches as `5 OUT OF 5`. The literal string fails, and hardcoding `'5 OUT OF 5'` couples the spec to cosmetic styling. Match on meaning instead:

```typescript
await expect(page).toMatchTextContent(/5 out of 5/i)   // robust
// not '5 out of 5' (fails on the transform), not '5 OUT OF 5' (pins the spec to CSS)
```

Case carries no meaning in rendered copy — the same reason search is case-insensitive — so this is the outcomes-not-implementation stance this file opens with, applied to text. The exception is when the displayed string is an identifier whose case is part of its value: a coupon code `SAVE20`, an invite token, a case-sensitive ID. There, assert the exact case, because `/save20/i` would pass on the wrong value.

Keep this separate from **specificity**. Case-insensitivity does not make a match looser on its own; an over-broad pattern does — `/error/i` also matches `no errors found`. Choose a pattern specific enough to avoid accidental substring hits, independent of case.

**Split label/value markup matches contiguously.** Because per-element text is joined with spaces, `<dt>Sleeps</dt><dd>4</dd>` lands in the matched string as `Sleeps 4`. So `toMatchTextContent('Sleeps 4')` matches a label/value split with no `page.$eval` workaround.

Contiguity holds between separate elements. A label and value inside one element that a line break separates — a `<br>`, a block child, or a flex item (`<p>Sleeps<br>4</p>`) — land as `Sleeps\n4`; match those with a whitespace-tolerant regex (`/Sleeps\s+4/`).

### What the selector matchers actually assert

`toHaveSelector` is a **presence-only** assertion: it checks that the selector is attached to the DOM, regardless of visibility. Passing `{ visible: true }` or `{ hidden: true }` does not narrow the check — a matching element that's hidden with `display: none` or a `visibility: hidden` style still passes `toHaveSelector`, the same as a visible one.

`toNotHaveSelector` requires true DOM absence. A present-but-hidden element — one still in the DOM but invisible via CSS — **fails** `toNotHaveSelector`; only an element that's actually unmounted or never rendered passes it.

The rest of the matcher set is presence/interaction-only: `toCheck`, `toClick`/`toClickButton`/`toClickLink`/`toClickSelector`, `toFill`, `toHaveChecked`, `toHaveLink`, `toHavePath`, `toHaveSelected`, `toHaveSelector`, `toHaveUnchecked`, `toHaveUnselected`, `toHaveUrl`, `toNotHaveSelector`, `toSelect`, `toUncheck` — none of these assert visibility directly. Two pairs are the exception: `toMatchTextContent`/`toNotMatchTextContent` skip CSS-hidden text, as covered above, and `toHaveValue`/`toNotHaveValue` read only a field a user can see, so a hidden or missing field fails both.

To tell hidden-but-mounted from absent, pair the presence check with a text check scoped to the element. A booking confirmation banner toggled with an `invisible` class (`visibility: hidden`) instead of being unmounted stays in the DOM but shows no text:

```typescript
await expect(page).toHaveSelector('.booking-confirmation')        // still mounted
await expect(page).toNotMatchTextContent(/booking confirmed/i, {
  selector: '.booking-confirmation',
})                                                                // but not shown
```

### Full Example

```typescript
import City from '#models/City.js'
import createAdminUser from '#spec/factories/AdminUserFactory.js'
import adminSignIn from '#spec/features/helpers/adminSignIn.js'

describe('Cities create', () => {
  it('allows an admin to create a new city from the index', async () => {
    const adminUser = await createAdminUser()

    await adminSignIn(adminUser, '/cities')

    await expect(page).toClickLink('New City')
    await expect(page).toHavePath('/cities/new')

    await expect(page).toFill('#name', 'Denver')
    await expect(page).toFill('#stateOrProvince', 'Colorado')
    await expect(page).toSelect('#country', 'united_states')
    await expect(page).toClickButton('Create City')

    await expect(page).toHavePath('/cities')
    await expect(page).toMatchTextContent('Denver')
    await expect(page).toMatchTextContent('Colorado')
  })
})
```

## Spec Organization

`context` is **not** a Vitest global — Vitest ships `describe` and `it` only. Dream's spec helpers manufacture it (`global.context = describe`) so that Psychic specs read RSpec-style, and the `.staticMethod` / `#instanceMethod` describe names below come from the same lineage. Use `context` freely; nothing needs importing.

### When spec'ing a function
Use `describe` for the outermost block and `context` blocks for different state:
```typescript
describe('calculatePrice', () => {
  context('when the item is on sale', () => {
    it('applies the discount', async () => { ... })
  })
})
```

### When spec'ing a class
Use `describe` for the class, `describe` for each public method (`.staticMethod` or `#instanceMethod`), and `context` for state:
```typescript
describe('Place', () => {
  describe('#destroy', () => {
    context('when the place has rooms', () => {
      it('cascades the soft delete', async () => { ... })
    })
  })
})
```

### Keep DRY with spec setup
Leverage nested `context` blocks to change only the one thing being tested:
```typescript
describe('V1/Host/PlacesController', () => {
  describe('POST create', () => {
    let options: CreatePlaceOptions

    beforeEach(async () => {
      // Set happy path defaults
      options = { name: 'Cozy Cabin', style: 'cabin', sleeps: 4 }
    })

    it('creates a Place', async () => { ... })

    context('when sleeps is negative', () => {
      beforeEach(() => { options.sleeps = -1 })
      it('returns 400', async () => { ... })
    })
  })
})
```

OpenAPI request validation may reject invalid model params before model validations run. In controller specs that use OpenAPI spec helpers, out-of-range or missing fields derived from model validators expect 400 — the same status the framework returns for param, request-body, and model-validation failures alike.

## Testing Principles

1. **Use real models** - Create records via factories, not mocks
2. **Don't stub Dream internals** - Never mock `.find()`, `.create()`, `.loaded()`, etc. ([Critical Rule 5](SKILL.md#critical-rules) carries why)
3. **In controller specs, use factories to create real models** - Let controllers leverage real Dream queries (never mocked). If a spec'd service/view-model fetches or transforms the data, you may mock it, but ensure its own spec covers the full variety of cases
4. **Test soft deletes by testing behavior** - Verify record is hidden (normal query) AND still present when scopes are removed
5. **Stub environment values with `vi.stubEnv` in `beforeEach` or the example** - app code still reads config through `AppEnv` ([Critical Rule 12](SKILL.md#critical-rules)) — see [Stubbing environment values in specs](#stubbing-environment-values-in-specs)

### Stubbing environment values in specs

`AppEnv.string` / `.integer` / `.boolean` are single methods discriminated by their argument, so `vi.spyOn(AppEnv, 'string')` returns the stubbed value for *every* variable read anywhere under test — the spec passes, then breaks an unrelated one once a second `AppEnv` read appears downstream. Stub the one variable instead; `AppEnv` reads `process.env` on every call, so it sees the stub:

```typescript
beforeEach(() => {
  vi.stubEnv('BEARBNB_MAPS_API_KEY', 'test-maps-key')
})
```

The generated `spec/unit/setup/hooks.ts` and `spec/features/setup/hooks.ts` end with `afterEach(() => { vi.unstubAllGlobals(); vi.unstubAllEnvs(); vi.useRealTimers() })`, so the stub ends with the example; if the app's setup files lack it, add it. Set env values only with `vi.stubEnv`: the setup never undoes a direct `process.env` write, `AppEnv.setString` included, so it leaks into later spec files.

`AppEnv.isTest`, `.nodeEnv` and the other environment getters read `NODE_ENV`, which Dream itself also reads, so spy on the getter rather than stubbing `NODE_ENV`: `vi.spyOn(AppEnv, 'isTest', 'get').mockReturnValue(false)`.

### Replacing a function a module exports

Import the module as a namespace and spy on the export, the same way you spy on a class's static method:

```typescript
import * as feesModule from '#services/Booking/fees.js'

vi.spyOn(feesModule, 'cleaningFee').mockReturnValue(0)
```

Code that imports `{ cleaningFee }` gets the spy. For a default export, spy on `'default'`. Don't `vi.mock` an app module. The unit and feature setup files statically import `initializePsychicApp`, which loads `conf/routes.ts`, every controller a route names as an argument (`r.get('/places', PlacesController, 'show')`), and everything those import before the spec's mock registers, so the mock is silently inert in that code even though the spec's own import sees it. A factory without a `default` export fails the whole spec file instead, because boot reads every model, controller and service through its default export: `No "default" export is defined on the … mock`.

## Background Worker Testing

Under the default `testInvocation: 'automatic'`, a backgrounded method runs before `.background(...)` returns, so a spec asserts on its effects directly. Manual mode and `WorkerTestUtils` (from `@rvoh/psychic-workers/utils`) are in [workers.md](workers.md#testing-workers).

### A job that throws fails the enqueuing request in specs, but not in prod

Under the default `automatic` invocation, a backgrounded method runs inline and **awaited** inside the call that enqueued it — the framework skips the queue and runs the job in place, rethrowing what it throws. So if the job throws, the error propagates back through `.background(...)` to the caller. A controller action that backgrounds a job and awaits it therefore returns an error status — usually 500 — **in specs** when the job throws.

In production the same job runs on a separate BullMQ worker. A throw there is retried per the queue's `defaultJobOptions` (set in `conf/initializers/workers.ts`) and lands in `failed` only once attempts are exhausted — none of it touching the HTTP response that was already returned. The "fire-and-forget" mental model — `await this.background(...)` returns once queued, the job's success or failure is independent of the request — holds in prod but **not** in specs.

Two practical consequences:

- A spec that drives a backgrounded job must stub or record any external I/O that job performs (HTTP, third-party clients). Because the job runs synchronously inside the request, an unstubbed call hits the network for real and, if it fails, 500s the spec. This is a frequent source of "works in isolation, flaky in the suite" feature/controller specs.
- The inline error propagation is useful — it surfaces job bugs the prod fire-and-forget path would bury — but it means a spec asserting on the request's status code is exercising a different path than production. Assert on the job's side effects, not on a status code that only differs because the job ran inline.

## Feature Spec Pattern

```typescript
describe('Host creates a Place', () => {
  beforeEach(async () => {
    const user = await createUser()
    await createHost({ user })
    await hostSignIn(user)
  })

  it('creates a new place via the form', async () => {
    await visit('/places/new', { baseUrl: AppEnv.string('CLIENT_APP_HOST') })
    await fillIn('#name', 'Cozy Cabin')
    await select('#style', 'cabin')
    await fillIn('#sleeps', '4')
    await clickButton('Create Place')

    await expect(page).toHavePath('/places')
    await expect(page).toMatchTextContent('Cozy Cabin')

    const place = await Place.firstOrFail()
    expect(place.name).toEqual('Cozy Cabin')
  })
})
```

### The API server runs in-process — stub the backend boundary directly

Feature specs start the `PsychicServer` inside the same Vitest worker as the spec (the generated `spec/features/setup/hooks.ts` starts the app and server once per process in `beforeAll`, then opens each spec file's page in a fresh context of a shared browser). The browser talks to that server over `localhost:<port>`, but the server runs the *same module instances* the spec can see. So `vi.spyOn(SomeService, 'method')` on backend modules intercepts server-side code that runs while the browser drives the front end — exactly as in a unit or controller spec. There's no separate process and no IPC barrier. `vi.mock` is the exception: it is inert on everything the setup file's static import loaded ([why](#replacing-a-function-a-module-exports)), so you spy on the runtime object instead.

This matters because a common (wrong) assumption is "a feature spec runs a real server I can't reach into, so I must use a live API key or record HTTP." Not so. To make a feature spec deterministic and offline, stub the backend boundary — an external API gateway, the clock, a third-party client — with `vi.spyOn` in the feature spec, the same way you would anywhere else. Reserve HTTP recording (Polly) for cases where you genuinely want to exercise the real client code path.

For a spy shared across specs (a `let` assigned in `beforeEach`, restored in `afterEach`), type it `MockInstance<typeof Obj.method>` (`import type { MockInstance } from 'vitest'`), not `ReturnType<typeof vi.spyOn>` — the latter resolves to `any` and passes `pnpm build:spec` but fails `no-unsafe-call`/`no-unsafe-member-access` at `pnpm lint`.

### Running a real external service: wrap the command, don't touch the harness

Occasionally a feature spec needs a real external dependency running rather than a stub — most often an emulator the front end and API both talk to (e.g. a Firebase Auth emulator). The harness assumes any such dependency is already listening: `globalSetup` launches the front-end dev servers (`PsychicDevtools.launchDevServer`), then the first spec file's `hooks.ts` `beforeAll` starts the in-process `PsychicServer` and the shared browser. None of that starts external services, and all of it may depend on them being up.

Supply the service from outside the harness by wrapping the existing spec command with the service's own runner, rather than editing `globalSetup` / `hooks.ts`. Prefer an `exec`-style launcher — one that starts the service, runs the wrapped command to completion, then tears it down — over a long-running "start" command, so each run owns a fresh instance and nothing leaks between runs:

```jsonc
// package.json — wrap the whole command; the harness is untouched
"fspec": "<service> exec '<existing fspec command>'"
```

Leave `uspec` unwrapped: unit specs don't drive the browser or the dev servers, so they shouldn't pay the startup cost or depend on the service's port.

## Organize Feature Specs by Actor and Scenario

Follow the BDD convention from Cucumber/RSpec: organize by **actor** (role/persona), with filenames as **third-person verb phrases** that describe what the actor does. The directory provides the subject; the filename completes the sentence — read as "**guest** browses places", "**host** creates a place".

```
spec/features/
  guest/
    places/
      browses-places.spec.ts
      views-place.spec.ts
      searches-places.spec.ts
      books-place.spec.ts
    favorites/
      manages-favorites.spec.ts
  host/
    places/
      creates-place.spec.ts
      updates-place.spec.ts
      deletes-place.spec.ts
      views-places.spec.ts
    rooms/
      creates-room.spec.ts
      updates-room.spec.ts
      deletes-room.spec.ts
      views-rooms.spec.ts
  visitor/
    places/
      browses-places.spec.ts
      searches-places.spec.ts
      views-place.spec.ts
    sign-up/
      signs-up-from-booking.spec.ts
      signs-up-from-favorite.spec.ts
```

Avoid flat naming like `guest-browses-places.spec.ts` — the directory structure carries the actor context. Avoid bare CRUD names like `create.spec.ts` or `index.spec.ts` — those are resource-oriented, not behavior-oriented.


### Waiting for the Browser

The test process and the browser run concurrently, so wait for an action's outcome before the next step or a database query. Page assertions (`toHavePath`, `toMatchTextContent`) retry until they pass or time out, so asserting the visible result is the wait:

```typescript
await clickButton('Create Place')
await expect(page).toHavePath('/places')        // the app navigates once the create succeeds
const place = await Place.firstOrFail()          // so the place exists now
```

`toHavePath` compares the pathname only, ignoring the query string, so it is a completion signal only when the path changes. If the route stays the same except for query params — a delete from `/places?placeId=123` that lands back on `/places` — the assertion passes at once, before the delete lands.

When the path doesn't change, or the app navigates before the write lands, wait on the eventual state instead. Poll the database for the actual outcome:

```typescript
await clickButton('Delete')
await expect
  .poll(async () => await Place.find(place.id))
  .toBeNull()                                   // waits for the delete to land
```

Or wait on a UI signal genuinely tied to the mutation finishing (a removed row, a success banner) — not on a `toHavePath` that was already true.

Failing both, start `page.waitForResponse(...)` before the action, matching the request's method and URL, and await it after; when the action fires several requests, start one waiter per request, each with a predicate only its own response matches (an ID in the URL, say). Avoid `page.waitForNetworkIdle`: it counts every request since the spec file's shared page opened, so one that `resetBrowserState` cut off between examples can stay counted and time out a later, unrelated example.
