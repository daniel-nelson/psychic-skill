# Dream Models - Detailed Reference

## Base Model

Every model inherits from `ApplicationModel` (`src/app/models/ApplicationModel.ts`), the app's Dream subclass that create-psychic generates.

## Model Organization & Namespacing

A model's file path under `src/app/models/` becomes its class name, table name, and namespace, so where you place it is a domain-modeling decision, not a generator mechanic. (For how the `g:resource` route / model-path / `--owning-model` arguments map to files, see [generators.md](generators.md#gresource-argument-contract).)

**Namespace a model by what it *is*, not by where it is routed or what owns it.** A model namespace should describe the model's identity, not its URL or its querying parent. Do not namespace a model under its route or association parent just because the endpoint is nested: a `Booking` routed at `v1/host/places/{}/bookings --owning-model=Place` is **not** `Place/Booking`. The nested route and `--owning-model` already give you parent-scoped queries; they say nothing about the model's namespace.

Use a `Parent/Child` namespace in two cases:

- **STI subtypes** — `Room/Bedroom`, `Room/Bathroom`. The namespace expresses "is a kind of." See [sti.md](sti.md).
- **Subdomain / bounded-context modules** — `Reservations/Booking`, `Billing/Invoice`. The namespace expresses which part of the application's domain the model belongs to.

A model that `belongsTo` two parents — a `Booking` belongs to both a `Place` and a `Guest` — stays top-level or goes in its subdomain module, never under one of them.

Getting the namespace wrong is expensive to undo: the model file path bakes into the class name, the table name, every import, the serializer/controller paths, and the migration. A later rename touches all of those plus generated types, OpenAPI, and front-end clients. Decide the namespace deliberately at generation time.

## Adding a variant of an existing concept

Some variants arrive as a new state of something that already exists: a listing a host is still working on — a draft `Place` that must not turn up in search, availability, or bookings. More than one shape is right here. Two of the ones people use, with what each actually costs:

**A `draft` boolean on `Place`.** One table, one model, one set of associations. Existing queries have to account for the flag, either at each call site or centrally with a `@deco.Scope({ default: true })` that filters drafts out of every `Place` query. The central scope is its own trade: code that is *about* drafts then has to lift it by name (`Place.removeDefaultScope('hideDrafts')`).

**`Place` and `DraftPlace` as siblings under a shared STI base.** Both are concrete children of a new base, so each filters to its own type and existing `Place.where(...)` still means only real places without a condition at any call site. `Place` keeps its own path and global name, so every existing reference to it keeps working — see [sti.md — Naming the base](sti.md#naming-the-base-two-sti-shapes) for where the base lives and what it is called. The direction matters: making `Place` itself the base and `DraftPlace` a child would *not* hide drafts from existing `Place` reads, because a base query deliberately returns every child.

```typescript
// app/models/Place/Base.ts — shared columns, and every association both children need
export default class BasePlace extends ApplicationModel {
  public type: DreamColumn<BasePlace, 'type'>

  @deco.BelongsTo('Host')
  public host: Host
  public hostId: DreamColumn<BasePlace, 'hostId'>

  @deco.HasMany('Booking')
  public bookings: Booking[]
}
```

```typescript
// app/models/Place.ts — DraftPlace is declared the same way in app/models/Place/Draft.ts
import BasePlace from '#models/Place/Base.js'

@STI(BasePlace)
export default class Place extends BasePlace {}
```

What that costs: STI children cannot declare associations, so everything `Place` declares relocates to the base; and a column only one child requires costs that child's own code a null check even though the database still enforces the requirement — see [sti.md — STI Child Migration](sti.md#sti-child-migration-alters-parent-table) for the generated shape.

These two are not the whole menu — a status enum, or a genuinely separate model where a stronger boundary earns it, stay available. The one shape that does not belong on the list is a second `draft_places` table carrying its own copy of `Place`'s columns and associations. That is not a trade-off: one concept now lives in two schemas that drift apart, and every association, validation, serializer, and query written for `Place` has to be written and maintained twice.

## Column Types

Use `DreamColumn<ModelClass, 'columnName'>` for all database-backed columns. The type is inferred from the database schema.

```typescript
public id: DreamColumn<User, 'id'>
public email: DreamColumn<User, 'email'>
public createdAt: DreamColumn<User, 'createdAt'>
public updatedAt: DreamColumn<User, 'updatedAt'>
```

**Never give a column field an `=` initializer.** Declare columns as bare fields. Dream serves column reads through prototype accessors and deletes any shadowing instance property after construction, so an initializer like `public status: DreamColumn<Place, 'status'> = 'draft'` is silently discarded — no error, the default just never takes effect. Set the default at the database layer instead (`col.defaultTo(value).notNull()` — see [migrations.md — NOT NULL columns and defaults](migrations.md)); fall back to a `@deco.BeforeCreate`/`@deco.BeforeSave` hook only for a caller-dependent value the DB can't express. To transform or clamp an *input* on write (normalize null, bound a range), use a custom getter/setter on the column — see [Transforming a column on write](#transforming-a-column-on-write).

**Decimal columns return JavaScript `number`, not `string` or a `Decimal` wrapper.** Dream's type-sync converts PostgreSQL `numeric`/`decimal` columns to TS `number`, so `DreamColumn<Place, 'latitude'>` resolves to `number | null` (or `number` if NOT NULL). No `Number(value)` coercion is needed when reading.

Use the serializer `precision` option (`.attribute('latitude', { precision: 7 })`, also supported on `.delegatedAttribute`) to round the rendered number to that many decimal places: at `precision: 2`, `1.1 + 2.2` (`3.3000000000000003`) renders as `3.3`. It changes only the rendered value; the OpenAPI shape is unchanged.

## Decorator Setup

Each model creates its own decorator instance. Generators emit the active form when the model declares any field-level `@deco.*` decorator (`@deco.BelongsTo`, `@deco.Validates`, `@deco.Encrypted`, etc.), and a commented form otherwise — with `Decorators` dropped from the merged `@rvoh/dream` import so ESLint doesn't flag it as unused:

```typescript
// Models that use @deco.* decorators (active form):
import { Decorators } from '@rvoh/dream'
const deco = new Decorators<typeof MyModel>()

// Freshly generated models with no field-level decorators (commented form):
// Uncomment when adding decorators (@deco.BelongsTo, @deco.Validates, etc.):
// import { Decorators } from '@rvoh/dream'
// const deco = new Decorators<typeof MyModel>()
```

`@SoftDelete` models follow the same rule; a generated STI child omits the commented block. `STI` and `SoftDelete` are class-level decorators imported directly from `@rvoh/dream` and are unaffected by this rule.

## Associations - Full Reference

### BelongsTo

Foreign key lives on THIS model. You must also declare the FK column.

```typescript
@deco.BelongsTo('User')
public user: User
public userId: DreamColumn<Post, 'userId'>

// Optional (nullable FK).
// The `optional` flag on a BelongsTo is the canonical declaration of nullability
// for that association. Serializer `rendersOne` and `delegatedAttribute` infer it,
// so don't restate `optional: true` in serializers — that's a DRY violation, and
// changing it in the serializer is almost always a mistake.
@deco.BelongsTo('User', { optional: true })
public approver: User | null
public approverId: DreamColumn<Post, 'approverId'>

// Custom FK column on THIS model (override the conventional `host_id`)
@deco.BelongsTo('Host', { on: 'ownerId' })
public owner: Host
public ownerId: DreamColumn<Place, 'ownerId'>

// Polymorphic BelongsTo
@deco.BelongsTo(['Host', 'Place', 'Room'], { polymorphic: true, on: 'localizableId' })
public localizable: Host | Place | Room
public localizableType: DreamColumn<LocalizedText, 'localizableType'>
public localizableId: DreamColumn<LocalizedText, 'localizableId'>

// Override the primary-key side of the join (defaults to `id`); pair with `on` to
// join on a natural key — see "Joining on a non-default key" below.
@deco.BelongsTo('Host', { primaryKeyOverride: 'externalId' })
public host: Host
public hostId: DreamColumn<Place, 'hostId'>

// Skip default scopes when loading
@deco.BelongsTo('Place', { withoutDefaultScopes: ['dream:SoftDelete'] })
public place: Place
public placeId: DreamColumn<Booking, 'placeId'>
```

#### BelongsTo Options

| Option | Type | Description |
|--------|------|-------------|
| `on` | column name | Custom foreign key column name |
| `optional` | boolean | Makes the association nullable (FK can be null) |
| `polymorphic` | boolean | Enables polymorphic association (requires `on`, model arg becomes an array) |
| `primaryKeyOverride` | column name \| null | Override the primary key column used for the join (defaults to `id`) |
| `withoutDefaultScopes` | scope name[] | Default scopes to skip when loading this association |

#### A required `BelongsTo` is a two-way non-nullable contract

`optional` is the single source of truth for whether a `BelongsTo` can be null. A non-optional `BelongsTo` (the default) is typed non-null and serializes to a non-nullable OpenAPI field — "required" means "always present" — and Dream defends that contract at both ends:

- **You may not conditionally load it.** A trailing constraint on a non-optional `BelongsTo` in `preload` / `load` / `leftJoinPreload` / `leftJoinLoad` is a **compile error** — the constraint could filter the parent out and null a field the spec declares non-nullable. (`innerJoin` / `leftJoin` are exempt; they don't hydrate a value.) See [querying.md — Conditions on associations in the chain](querying.md).
- **It registers a `requiredBelongsTo` validation for you.** Saving without the parent fails Dream validation before Postgres sees it, and `.errors` is keyed by the *association* name (`{ place: ['requiredBelongsTo'] }`), not the foreign key column. Never declare `@deco.Validates('requiredBelongsTo')` yourself.
- **Accessing it when null throws `MissingRequiredBelongsToAssociation`.** When an *internal* mechanism nulls a required parent — a default scope (e.g. soft-delete) filtered it out, the row's STI `type` is not the child the association targets, or the parent row was hard-deleted leaving a dangling FK — the getter throws this error instead of returning a null the types say is impossible.

The runtime error is a modeling bug, so the fix is a model change, not a looser spec:

- add `dependent: 'destroy'` to the inverse `HasOne` / `HasMany` so no child outlives its parent,
- add `withoutDefaultScopes: ['dream:SoftDelete']` to the `BelongsTo` when the child must still reach a soft-deleted parent (a past `Booking` whose `Place` was delisted), or
- mark the `BelongsTo` `optional: true` if absence is legitimate — which makes the OpenAPI field nullable and re-allows conditional loading.

#### Anchor polymorphism to a stable model

When a record participates polymorphically in more than one direction, don't stack the polymorphic ownership directly onto a model that also has to stay generic elsewhere — the association shape becomes ambiguous and call sites get hard to read. Introduce a stable join model that owns the participant polymorphism and acts as the fixed boundary; the other polymorphic axis hangs off that boundary instead of off the same generic model.

```text
ConversationParticipant         # stable table — the polymorphic boundary
  ├── participant: polymorphic Guest | Host
  └── conversationThreads
ConversationThread
  ├── conversationParticipantId  # plain BelongsTo to the stable model
  └── context: polymorphic Booking | Place | ...
```

`ConversationParticipant` is the constant table: its `participant` association resolves to the domain record (`Guest` or `Host`), and the second polymorphic axis (`context`) lives on `ConversationThread` rather than being layered onto the participant. The call site stays readable — `conversationParticipant.participant` and `conversationThread.context` — and each model has exactly one polymorphic association to reason about.

### HasMany

Foreign key lives on the ASSOCIATED model.

```typescript
@deco.HasMany('Post')
public posts: Post[]

// With cascade delete
@deco.HasMany('Post', { dependent: 'destroy' })
public posts: Post[]

// With order
@deco.HasMany('Room', { order: 'position' })
public rooms: Room[]

// With conditions on the associated model
@deco.HasMany('Post', { and: { published: true } })
public publishedPosts: Post[]

// OR conditions — matches posts that are EITHER featured OR published
@deco.HasMany('Post', { andAny: [{ featured: true }, { published: true }] })
public visiblePosts: Post[]

// NOT conditions — excludes archived posts
@deco.HasMany('Post', { andNot: { archived: true } })
public activePosts: Post[]

// selfAnd — ADDS a condition on top of the normal FK join: an associated column must
// equal a column on THIS model. Format: { associatedColumn: 'thisModelColumn' }.
// (`peakSeasonMonth` on Place and `checkInMonth` on Booking are illustrative columns.)
@deco.HasMany('Booking', { selfAnd: { checkInMonth: 'peakSeasonMonth' } })
public peakSeasonBookings: Booking[]
// SQL: bookings.place_id = this.id  AND  bookings.check_in_month = this.peak_season_month
//      └──── normal FK join (kept) ───┘    └──────── selfAnd condition (added) ────────┘

// selfAndNot — excludes associated records where the columns match. A room's siblings
// are the other rooms in its Place, excluding itself.
@deco.HasMany('Room', { through: 'place', source: 'rooms', selfAndNot: { id: 'id' } })
public siblingRooms: Room[]
// SQL: ... AND rooms.id != this.id   (joined through the shared Place)

// Through (many-to-many) — `through` names a LOCAL association, so declare both:
// the `hostPlaces` join and the `hosts` reach across it.
@deco.HasMany('HostPlace')
public hostPlaces: HostPlace[]

@deco.HasMany('Host', { through: 'hostPlaces' })
public hosts: Host[]

// Nested through — same rule, chained: `through` names a LOCAL association (`bookings`),
// and `source` picks the intermediate's association when its name differs. Multi-hop
// chains, and where each hop belongs, are covered in full after the options table below.
@deco.HasMany('Booking')
public bookings: Booking[]

@deco.HasMany('Guest', { through: 'bookings', source: 'guest' })
public guests: Guest[]

// Polymorphic
@deco.HasMany('LocalizedText', { polymorphic: true, on: 'localizableId', dependent: 'destroy' })
public localizedTexts: LocalizedText[]

// With distinct
@deco.HasMany('Tag', { through: 'postTags', distinct: true })
public uniqueTags: Tag[]

// Custom FK column on the associated table (override the conventional `host_id`)
@deco.HasMany('Place', { on: 'ownerId' })
public properties: Place[]
// SQL: places.owner_id = this.id
// (For `on` + `primaryKeyOverride` together — joining on a natural key — see below.)

// Skip default scopes when loading
@deco.HasMany('Booking', { withoutDefaultScopes: ['dream:SoftDelete'] })
public allBookings: Booking[]  // includes soft-deleted bookings
```

#### HasMany Options

| Option | Type | Description |
|--------|------|-------------|
| `and` | conditions object | WHERE conditions on the associated model's columns. Supports `DreamConst.passthrough` and `DreamConst.required` values |
| `andAny` | conditions object[] | OR conditions — association matches records satisfying ANY of the condition sets |
| `andNot` | conditions object | NOT conditions — excludes associated records matching these conditions |
| `dependent` | `'destroy'` | Cascade-delete the associated record(s) when this record is destroyed. **This is the standard answer when destroying a parent fails because of an FK constraint from a child.** Add `dependent: 'destroy'` to the parent's HasMany/HasOne — do not write a `BeforeDestroy` hook to manually delete children, and do not change the FK to `ON DELETE CASCADE` at the database level (which would bypass Dream's lifecycle and soft-delete handling). It goes on the association that sees every child, never on one carrying an `and` condition — see below |
| `distinct` | column name \| boolean | Apply DISTINCT to the query (pass `true` for the primary key, or a specific column name) |
| `on` | column name | Custom foreign key column name on the associated model |
| `order` | column name \| order object | Default ordering for the association |
| `polymorphic` | boolean | Enables polymorphic association (requires `on`) |
| `primaryKeyOverride` | column name \| null | Override the primary key column used for the join |
| `selfAnd` | `{ associatedCol: 'thisCol' }` | Adds a join condition **on top of the normal FK join** — an associated column must equal a column on this model (e.g., `{ position: 'featuredRoomPosition' }` → `AND associated.position = this.featured_room_position`) |
| `selfAndNot` | `{ associatedCol: 'thisCol' }` | Inverse of `selfAnd` — excludes associated records where the columns match (e.g., `{ id: 'id' }` → `WHERE associated.id != this.id`) |
| `source` | association name | For through associations: the association name on the intermediate model |
| `through` | association name | Load through an intermediate association (many-to-many) |
| `withoutDefaultScopes` | scope name[] | Default scopes to skip when loading this association |

**Through associations** (`through` option) cannot use: `dependent`, `primaryKeyOverride`, `withoutDefaultScopes`, `on`, or `polymorphic`.

**`dependent: 'destroy'` goes on the unconditioned association.** The cascade reaches exactly what that association's own definition matches, so where `Place` declares both `@deco.HasMany('Booking', { and: { status: 'confirmed' } })` and a plain `@deco.HasMany('Booking')`, it belongs on the plain one. On the conditioned one, the remaining bookings stay live under a soft-deleted place, and a hard delete is refused outright by their `ON DELETE RESTRICT` foreign key, rolling the transaction back.

**`through` names an association declared on the *same* model** — Dream resolves it against this model's own association metadata, so the named association must exist here or the through has nothing to walk. Every hop in a chain is therefore an ordinary association on the model at that hop; a multi-hop reach is built by declaring one through per model, each naming the next model's association.

**`through` traverses `BelongsTo` hops too, not only `HasMany`/`HasOne`, and a `through` can point at another `through`** to span any number of hops. The classic case reaches *down* a many-to-many; the same mechanism reaches *up* the ownership tree over `BelongsTo` intermediates. Reaching the owning `Host` from a `Booking` (`Booking →(BelongsTo) Room →(BelongsTo) Place →(BelongsTo) Host`) is one association per model, each pointing at the next:

```typescript
// Place.ts — the concrete top of the chain
@deco.BelongsTo('Host')
public host: Host

// Room.ts — `place` is the local association `through: 'place'` names;
// `host` here is itself a through, so it can be the target of a further hop
@deco.BelongsTo('Place')
public place: Place
@deco.HasOne('Host', { through: 'place' })
public host: Host

// Booking.ts — `through: 'room'` names Booking's own `room` association, whose
// `host` is a through; Dream keeps unwinding until it hits Place's concrete BelongsTo
@deco.BelongsTo('Room')
public room: Room
@deco.HasOne('Host', { through: 'room' })
public host: Host
```

`host` is now one association name on `Booking`, usable with `preload`, `associationQuery`, `association`, or a serializer, replacing a per-hop preload of `room` and `place` and the `booking.room?.place?.host` walk. A chain over an optional `BelongsTo` is nullable — type it `Host | null`. Condition and shaping clauses work on `through` associations too (`and`, `andNot`, `andAny`, `selfAnd`, `selfAndNot`, `order`, `distinct`), at any position in a chain — on the association you load directly, on an intermediate that a further through reaches across, and whether the hop's source is a concrete association or itself another `through`. Each hop's clauses shape the join of that hop's own target model (the model its property is typed as), referencing the target's columns, never an intermediate join table's; for `selfAnd`/`selfAndNot`, the "self" columns come from the model the clause is declared on. Multiple hops' `order`s compose rather than override — each is appended to the ORDER BY in join order. Two limits: a hop whose `and` uses `DreamConst.required` cannot be bridged across (see [DreamConst in Association Conditions](#dreamconst-in-association-conditions)), and a `distinct`-carrying through association loads with `preload` or `innerJoin` but not `leftJoinPreload` (Postgres rejects `leftJoinPreload`'s hydration `ORDER BY` alongside the association's `DISTINCT ON`).

**`source` defaults to the association's own name, matched by name (not by target model).** In each hop above, `source` is omitted because the next model's association is also named `host`; Dream looks up an association with the property's name, then with its singular (`guests` finds `guest`). This is what disambiguates an intermediate that has two associations of the *same* target model (e.g. a `Room` with both `host` and `substituteHost`, both `BelongsTo('Host')`) — the name match picks the right one. `source: '...'` is required when the intermediate has an association under neither name (as in `recentGuests` below, whose intermediate association is `guest`).

#### Every hop applies its own default scopes, including soft delete

A `through` chain joins each intermediate under that model's default scopes, so a soft-deleted intermediate makes the chain resolve `null` (`HasOne`) or `[]` (`HasMany`) with no error — as if the row never existed. A hop skips the scopes its own association lists in `withoutDefaultScopes` (`through` itself takes none), so `through: 'allBookings', source: 'guest'` on `Place` reaches the guests of soft-deleted bookings. `removeDefaultScope` at the root of a query lifts the scope on every hop (see [Removing Default Scopes](#removing-default-scopes)).

#### Where a hop belongs: compose across models, or stack on the origin

A deep reach can be built two ways, and they are capability-equivalent — same joins, same `source` resolution on the destination model. The choice is only *where the intermediate `through`s are declared*.

**Compose across models** (the default) — declare each `through` on the model whose relationship it describes, then let higher models point their `source` at it. A `Host.guests` reach runs `Host.places` → `Place.guests` (itself a through over the `Booking` join) → `Guest`, each hop living on its natural model. `Place.guests` is then reusable: `Host.guests`, a future `City.guests`, and any other consumer inherit one definition, and a change to how `Booking` links `Place` and `Guest` lands in one place.

**Stack on the origin** — declare the intermediate `through`s on the origin model instead. This is the *correct* choice when a middle hop carries an **origin-relative** condition or order — a filter describing how this origin views the path, not an intrinsic fact about the middle model:

```typescript
// Host.ts — recent bookings' guests. The "recent" filter belongs to the host's view,
// so the filtered intermediate (`recentBookings`) is declared here, not on Place.
@deco.HasMany('Booking', { and: { createdAt: () => range(DateTime.now().minus({ week: 1 })) } })
public recentBookings: Booking[]
@deco.HasMany('Guest', { through: 'recentBookings', source: 'guest' })
public recentGuests: Guest[]
```

Default to composing; stack on the origin only when the intermediate would exist solely for this one reach, or a hop needs an origin-relative filter/order. The two mix freely within a chain.

### HasOne

Like HasMany but returns a single instance.

```typescript
@deco.HasOne('Profile')
public profile: Profile

// With cascade delete
@deco.HasOne('Profile', { dependent: 'destroy' })
public profile: Profile

// With condition using passthrough
@deco.HasOne('LocalizedText', {
  polymorphic: true,
  on: 'localizableId',
  and: { locale: DreamConst.passthrough },
})
public currentLocalizedText: LocalizedText

// With required condition — every query must supply the value with `{ and: { locale } }`
@deco.HasOne('LocalizedText', {
  polymorphic: true,
  on: 'localizableId',
  and: { locale: DreamConst.required },
})
public requiredLocalizedText: LocalizedText

// OR conditions
@deco.HasOne('Address', { andAny: [{ type: 'home' }, { primary: true }] })
public primaryAddress: Address

// NOT conditions
@deco.HasOne('Profile', { andNot: { deactivated: true } })
public activeProfile: Profile

// selfAnd — adds a condition on top of the FK join (see HasMany for details).
// A Place names its featured room by position (`featuredRoomPosition`), so rooms can be
// reordered without touching a foreign key.
@deco.HasOne('Room', { selfAnd: { position: 'featuredRoomPosition' } })
public featuredRoom: Room
// SQL: rooms.place_id = this.id  AND  rooms.position = this.featured_room_position

// Through
@deco.HasOne('CompositionAsset', { through: 'mainComposition' })
public mainCompositionAsset: CompositionAsset

// Skip default scopes
@deco.HasOne('Profile', { withoutDefaultScopes: ['dream:SoftDelete'] })
public profileIncludingDeleted: Profile
```

#### HasOne Options

| Option | Type | Description |
|--------|------|-------------|
| `and` | conditions object | WHERE conditions on the associated model's columns. Supports `DreamConst.passthrough` and `DreamConst.required` values |
| `andAny` | conditions object[] | OR conditions — association matches records satisfying ANY of the condition sets |
| `andNot` | conditions object | NOT conditions — excludes associated records matching these conditions |
| `dependent` | `'destroy'` | Cascade-delete the associated record when this record is destroyed. Same rule as [HasMany](#hasmany-options) — it goes on the association that sees every child, so not on a `HasOne` carrying an `and` condition; returning at most one record either way does not make that condition harmless |
| `on` | column name | Custom foreign key column name on the associated model |
| `polymorphic` | boolean | Enables polymorphic association (requires `on`) |
| `primaryKeyOverride` | column name \| null | Override the primary key column used for the join |
| `selfAnd` | `{ associatedCol: 'thisCol' }` | Adds a join condition **on top of the normal FK join** — an associated column must equal a column on this model (e.g., `{ position: 'featuredRoomPosition' }` → `AND associated.position = this.featured_room_position`) |
| `selfAndNot` | `{ associatedCol: 'thisCol' }` | Inverse of `selfAnd` — excludes associated records where the columns match (e.g., `{ id: 'id' }` → `WHERE associated.id != this.id`) |
| `source` | association name | For through associations: the association name on the intermediate model |
| `through` | association name | Load through an intermediate association |
| `withoutDefaultScopes` | scope name[] | Default scopes to skip when loading this association |

**Through associations** (`through` option) cannot use: `dependent`, `primaryKeyOverride`, `withoutDefaultScopes`, `on`, or `polymorphic`.

### Joining on a non-default key (`on` + `primaryKeyOverride`)

By default an association joins the conventional foreign key to the primary key — `associated.<model>_id = this.id`. Two options override the sides of that join, and used **together** they let you associate on any column pair, such as a natural key (a `uuid`) rather than the id-based FK:

- `on` — the column that **holds the reference**, on whichever side owns the FK. For `BelongsTo` it's a column on this model; for `HasMany` / `HasOne` it's a column on the associated model.
- `primaryKeyOverride` — the column the reference **matches against** on the other side, instead of the default `id`.

The join becomes `<fk-holder>.[on] = <other-side>.[primaryKeyOverride]`.

```typescript
// Associate Booking and Guest by a public `uuid` instead of the numeric `guest_id` → `id`.
// (`Guest.uuid` and `Booking.guestUuid` are illustrative columns.)

// Booking owns the reference:
@deco.BelongsTo('Guest', { on: 'guestUuid', primaryKeyOverride: 'uuid' })
public guest: Guest
public guestUuid: string

// Guest's inverse:
@deco.HasMany('Booking', { on: 'guestUuid', primaryKeyOverride: 'uuid' })
public bookings: Booking[]

// Both resolve to:  bookings.guest_uuid = guests.uuid
```

This is distinct from `selfAnd`: `on` / `primaryKeyOverride` change **which columns the join uses**, while `selfAnd` keeps the FK join and **adds** a second condition on top of it. And unlike `and` — which filters the associated row against a literal value — all three name real join columns.

### DreamConst in Association Conditions

The `and` option on HasMany and HasOne supports two special `DreamConst` values instead of fixed values:

- **`DreamConst.passthrough`** — the value is provided at query time via `.passthrough({ column: value })`. Throws `MissingRequiredPassthroughForAssociationAndClause` if the value is `undefined`.
- **`DreamConst.required`** — the value must be provided via `{ and: { column: value } }` conditions whenever the association is used in any query — `load`, `preload`, `innerJoin`, `leftJoin`, `associationQuery`, etc. Throws `MissingRequiredAssociationAndClause` if the value is not provided. The value can only be supplied for the association actually named in the query, so an association carrying `DreamConst.required` cannot serve as an intermediate hop of a `through` chain — bridging across it always throws.

Both are required — the difference is *how* the value is supplied. Use `passthrough` when the value comes from broad query context (e.g., locale from a request header). Use `required` when the value is specific to a particular association loading call.

**Neither can be combined with `dependent: 'destroy'`.**

```typescript
import { DreamConst } from '@rvoh/dream'

// passthrough — value supplied via .passthrough() on the query
@deco.HasOne('LocalizedText', {
  polymorphic: true, on: 'localizableId',
  and: { locale: DreamConst.passthrough },
})
public currentLocalizedText: LocalizedText

// Query must include .passthrough({ locale: 'en-US' })
await Place.passthrough({ locale: 'en-US' }).preloadFor('default').all()

// undefined causes MissingRequiredPassthroughForAssociationAndClause — use null instead
await Place.passthrough({ locale: this.currentUser?.locale ?? null }).preloadFor('default').all()

// required — value supplied via { and: {...} } in the chain
@deco.HasOne('Preference', {
  and: { category: DreamConst.required },
})
public preference: Preference

// The value must be provided in any query that touches this association:
await user.load('preference', { and: { category: 'notifications' } }).execute()
await user.associationQuery('preference', { and: { category: 'notifications' } }).first()
await User.preload('preference', { and: { category: 'notifications' } }).all()
await User.innerJoin('preference', { and: { category: 'notifications' } }).all()
```

## Hooks - Full Reference

### Before Hooks (run on save, before its validations and the DB write)

```typescript
@deco.BeforeCreate()
public setDefaults(this: Place) {
  if (!this.status) this.status = 'draft'
}

@deco.BeforeUpdate()
public trackChanges(this: Place) { ... }

@deco.BeforeSave()  // Runs on BOTH create and update
public normalizeEmail(this: User) {
  if (this.email) this.email = this.email.toLowerCase()
}

@deco.BeforeDestroy()
public validateCanDelete(this: Place) { ... }

// Conditional hooks
@deco.BeforeSave({ ifChanging: ['email'] })
public validateNewEmail(this: User) { ... }
```

**Do not call `save()` or `update()` on `this` from inside its own lifecycle hook.** If the hook is changing attributes on the record being persisted, use a before hook and assign the values directly so Dream persists them in the original write:

```typescript
// GOOD: same-record changes belong in a before hook.
@deco.BeforeSave()
public normalizeAddress(this: Place) {
  if (this.city) this.city = this.city.trim()
}

// BAD: this starts another persistence cycle from inside this model's hook.
@deco.AfterSave()
public async normalizeAddress(this: Place) {
  if (this.city) await this.update({ city: this.city.trim() })
}
```

Use after hooks for side effects that require the row to already exist, such as creating associated records or delegating to a service. If that side effect writes other records, pass the provided `txn` through; if it must run after commit, use a `Commit` hook variant.

### After Hooks (run after the DB write)

```typescript
import { Dream, DreamTransaction } from '@rvoh/dream'

@deco.AfterCreate()
public async createDefaults(this: Host, txn: DreamTransaction<Dream> | null) {
  // Inline for simple cases
  await this.txn(txn).createAssociation('profile', {})
}

@deco.AfterCreate()
public async seedRooms(this: Place, txn: DreamTransaction<Dream> | null) {
  // Delegate to a service for non-trivial logic; pass txn so all writes are atomic
  await SeedDefaultRooms.call(this, txn)
}

@deco.AfterUpdate({ ifChanged: ['status'] })
public logStatusChange(this: Place) { ... }

@deco.AfterSave()  // Both create and update
public updateCache(this: Place) { ... }

@deco.AfterDestroy()
public cleanupReferences(this: Place) { ... }
```

**Hook signature.** Non-commit hooks (`AfterCreate`, `AfterUpdate`, `AfterSave`, `AfterDestroy`, and their `Before*` counterparts) receive the current transaction as a single argument. Type it as `DreamTransaction<Dream> | null` (imported from `@rvoh/dream`). Pass it through to any service the hook delegates to so all DB writes participate in the same transaction:

```typescript
import { Dream, DreamTransaction } from '@rvoh/dream'

export default class SeedDefaultRooms {
  public static async call(place: Place, txn: DreamTransaction<Dream> | null = null) {
    await Bedroom.txn(txn).create({ place })
    await Bathroom.txn(txn).create({ place })
  }
}
```

**A create or update hook's `txn` is `null` unless the write runs inside a transaction** — one the caller started, or the per-batch transaction of a `{ lock: true }` query update. Dream opens no transaction around `Model.create()` or an instance `update()` for its hooks. The `txn` parameter is only non-null when the caller wraps the create in `ApplicationModel.transaction(async txn => await Model.txn(txn).create(...))`. Hooks should still accept and propagate `txn` so that *if* the create happens inside a transaction, the side effects are atomic with it.

`Model.txn(null).create(...)` is a no-op variant — the same service can be called from a hook (with `txn` possibly null) or from a controller (with `null`).

**Commit hooks do not receive a txn argument** because the transaction has already committed by the time they run.

### After Commit Hooks (run AFTER transaction commits)

**CRITICAL**: Always use commit hooks when queuing background jobs from model lifecycle hooks. This applies whether the hook calls a backgrounded service or backgrounds the model itself. It prevents races where the job runs before the transaction commits, so the worker cannot see a newly-created row or sees stale persisted data after an update.

```typescript
@deco.AfterCreateCommit()
public async sendWelcomeEmail(this: Guest) {
  await GuestMailerService.sendWelcome(this)
}

@deco.AfterUpdateCommit({ ifChanged: ['status'] })
public async notifyStatusChange(this: Place) {
  await NotificationService.placeStatusChanged(this)
}

@deco.AfterSaveCommit()
public invalidateCache(this: Place) { ... }

@deco.AfterDestroyCommit()
public removeFromSearchIndex(this: Place) { ... }
```

**Gating on an encrypted property.** When the gated property is `@deco.Encrypted`, list the persisted column name `encrypted<Name>` in `ifChanged` (e.g. `ifChanged: ['encryptedPhone']`), not the plaintext virtual (`phone`). `ifChanged` is typed over the real persisted columns (`DreamColumnNames`); changing the virtual marks the underlying `encrypted<Name>` column dirty, which is what change detection sees.

**A commit hook that throws rejects its writer after the write has committed.** The `create`, `update` or `destroy` — or the enclosing `ApplicationModel.transaction(...)` — rejects, skipping the code after it and any later commit hooks, and nothing rolls back. A failed `background(...)` in a `Booking` `@deco.AfterUpdateCommit` leaves the booking confirmed with nothing enqueued. For work that must not be lost, see [workers.md](workers.md#work-that-must-not-be-lost-after-a-commit).

### Hook order around a `dependent: 'destroy'` cascade

A destroy runs the record's own `beforeDestroy` hooks **first**, then the `dependent: 'destroy'` cascade, then `afterDestroy` — so a `beforeDestroy` on `Place` still sees its `Room` records present, and an `afterDestroy` sees them gone. Work that must read, count, or archive the children belongs in `beforeDestroy`; work that assumes they are already deleted belongs in `afterDestroy`, which still runs inside the destroy's transaction.

`undestroy()` goes the other way: the deepest descendants are restored first and the record itself last. A child's `afterUpdate` therefore runs while its parent still carries a non-null `deletedAt`, so an association read back to the parent through the parent's own default scopes finds nothing. Read it with `.removeDefaultScope('dream:SoftDelete')`, or move the work to the parent's `afterUpdate`, which runs after the whole cascade.

## Validations

```typescript
@deco.Validates('presence')
public name: DreamColumn<Place, 'name'>

@deco.Validates('length', { min: 4, max: 64 })
@deco.Validates('contains', '@')
public email: DreamColumn<Guest, 'email'>

@deco.Validates('numericality', { min: 1, max: 16 })
public sleeps: DreamColumn<Place, 'sleeps'>

// Custom validation method
@deco.Validate()
public validateStayDates(this: Booking) {
  if (this.startsOn && this.endsOn && this.endsOn.valueOf() <= this.startsOn.valueOf()) {
    this.addError('endsOn', 'must be after startsOn')
  }
}
```

The presence of a non-optional `BelongsTo` is validated for you — see [A required `BelongsTo` is a two-way non-nullable contract](#a-required-belongsto-is-a-two-way-non-nullable-contract).

Checking validity:
```typescript
const guest = Guest.new({ email: 'bearmail.com' })
if (guest.isInvalid) {
  console.log(guest.errors.email) // ['contains']
}
```

### Constraints and validations

A database constraint and a model validation for the same rule do different jobs. The constraint is the guarantee. It holds against every writer, including ones that never load the model (a `skipHooks` update, raw Kysely, `psql`), and against two requests that both pass a check before either writes. The validation is the feedback. It runs before the row is written and lists every failing field in `.errors`, which a controller returns to the client deliberately ([returning `.errors`](controllers.md#automatic-error-handling)). The database stops at the first violation and names no field. Psychic answers that with a bare `400`, or a `500` for a unique violation unless the action [catches it](controllers.md#409-from-a-database-constraint).

So a rule that must always hold gets a constraint in the migration: `notNull()`, a foreign key, a Postgres enum, a check constraint, a unique index. Add the validation when user input can break the rule. Dream has no uniqueness validation: uniqueness is a unique index, or, when it holds only for some rows, a [partial unique index](soft-delete.md#natural-key-unique-indexes) with a `WHERE` predicate.

## Scopes

```typescript
// Named scope - called explicitly
@deco.Scope()
public static active(query: Query<Place>) {
  return query.where({ status: 'active' })
}

// Default scope - applied to ALL queries automatically
@deco.Scope({ default: true })
public static hideArchived(query: Query<Booking>) {
  return query.where({ archivedAt: null })
}

// Usage
const places = await Place.scope('active').all()

// Bypass default scopes
const withArchived = await Booking.removeDefaultScope('hideArchived').all()
const specificPlace = await Place.removeDefaultScope('dream:SoftDelete').findOrFail(id)
```

### Default Scopes

Default scopes are automatically applied to every query. They are used sparingly for cross-cutting concerns that should always apply unless explicitly removed.

Dream provides two built-in default scopes:
- **`dream:SoftDelete`** — added by `@SoftDelete()`, hides records where `deletedAt` is not null. See [soft-delete.md](soft-delete.md).
- **`dream:STI`** — added by `@STI()`, restricts STI child queries to their type

Models can also define custom default scopes:

```typescript
@deco.Scope({ default: true })
public static hideArchived(query: Query<Booking>) {
  return query.where({ archivedAt: null })
}
```

### Removing Default Scopes

Removing a default scope is for reaching records the scope deliberately hides, when the operation is about those records — see [soft-delete.md](soft-delete.md) for one case.

`removeDefaultScope('scopeName')` works on model classes and query chains, and names the one scope it lifts, so the call site shows what it bypassed and every other default scope — including any enforcing access control — stays on.

`dream:STI` cannot be bypassed. An STI child query always carries its type discriminator; to span a base model's registered children, query the base model.

A removal propagates to every model the query reaches — anything loaded in the same query (`preload`, `preloadFor`, `leftJoinPreload`) comes back with that scope lifted, not just the root. It does not outlive the query: a later `associationQuery` or `load` off a returned instance starts from the defaults again.

```typescript
// Name the scope you need to bypass
await Place.removeDefaultScope('dream:SoftDelete').where({ style: 'cabin' }).all()
await Booking.removeDefaultScope('hideArchived').all()
await Place.removeDefaultScope('dream:SoftDelete').findOrFail(id)

// Chains too, including association queries
await user.associationQuery('places').removeDefaultScope('dream:SoftDelete').all()
```

An empty result after a targeted removal may be the correct answer — the row may not exist, or the `where` may not match. If another default scope is hiding it, chain that scope's name too.

### Inspecting Default Scopes (for AI agents)

The `schema` exported from `api/src/types/dream.ts` (`src/types/dream.ts` for api-only applications) contains the default scopes for any model:

```typescript
import { schema } from '#src/types/dream.js'

// schema[dreamModelInstance.table].scopes.default
// Returns an array of strings, e.g. ['dream:STI', 'dream:SoftDelete']
```

## Query Operators

```typescript
import { ops } from '@rvoh/dream'

// Comparison
ops.greaterThan(value)
ops.greaterThanOrEqualTo(value)
ops.lessThan(value)
ops.lessThanOrEqualTo(value)
ops.equal(value)
ops.not.equal(value)

// Collections
ops.in([1, 2, 3])
ops.not.in([1, 2, 3])

// String matching
ops.like('%pattern%')      // PostgreSQL LIKE — operator itself is case-sensitive
ops.ilike('%PATTERN%')     // PostgreSQL ILIKE — operator forces case-insensitive
ops.match('^[A-Z]')        // Regex
ops.match('^[A-Z]', { caseInsensitive: true })

// Fuzzy search (requires the pg_trgm extension; a GIN index keeps it fast)
ops.similarity('search term')
ops.wordSimilarity('search term')
ops.similarity('term', { score: 0.2 })

// Array columns
ops.any(5)                    // Array contains value
ops.equal(['a', 'b'])         // Array equals exactly this array, in this order
ops.not.equal(['a', 'b'])

// NULL checks
await Model.where({ field: null }).all()      // IS NULL
await Model.whereNot({ field: null }).all()    // IS NOT NULL
```

**`ops.like` vs `ops.ilike` — column-type-dependent behavior.** Against a regular `text` / `varchar` column, `ops.like` is case-sensitive and `ops.ilike` is case-insensitive — the operators differ. Against a `citext` column (case-insensitive text — see [migrations.md "citext"](migrations.md)), both operators match case-insensitively because the type itself ignores case; equality (`where({ name: 'sally' })`) on citext is case-insensitive for the same reason.

Because the case-sensitivity of `ops.like` is invisible at the call site (it depends on the column's type, not the operator), prefer `ops.ilike` when case-insensitivity is the intended semantic — the operator name documents the intent. Reach for `ops.like` only when case-sensitivity is intentional, in which case the column should be `text` / `varchar`, not `citext`.

**Negating a value also matches NULL.** `ops.not.equal`, `ops.not.in`, `whereNot`, and `andNot` against a non-null value match rows whose column is NULL: a `Room` whose `position` was never set is not position 1, so `Room.where({ position: ops.not.equal(1) })` returns it. Raw SQL's three-valued logic drops that row instead — `position != 1` is UNKNOWN when `position` is NULL — so a query written from SQL habit expects a smaller result set than Dream returns, and a `.update()` or `.destroy()` on that negated `where` writes to the NULL rows too. The exception is the null literal itself: `whereNot({ position: null })` compiles to `IS NOT NULL`, as shown above.

## Special Decorators

```typescript
// Soft Delete - adds deletedAt-based soft deletion and a default scope (dream:SoftDelete)
// that hides deleted records. See soft-delete.md for full documentation.
@SoftDelete()
export default class Place extends ApplicationModel { ... }

// ReplicaSafe - opts this model into reading from a read replica when one is
// configured. See "Replica Safety" section below for routing rules and per-call overrides.
@ReplicaSafe()
export default class Place extends ApplicationModel { ... }

// Sortable - maintains 1-based position within scope
@deco.Sortable({ scope: 'place' })
public position: DreamColumn<Room, 'position'>
// Requires deferrable unique constraint in migration
// Under @SoftDelete, the position column must be nullable — see soft-delete.md#sortable-position-columns
// Inside a transaction, a sortable write MUST be bound with .txn(txn) — see Transactions below

// Encrypted - auto encrypt/decrypt
@deco.Encrypted()
public phone: DreamColumn<User, 'phone'>
// DB column is 'encrypted_phone', model property is 'phone'
// extractParams and model-derived OpenAPI request bodies use the public property
// name (`phone`), not the encrypted DB column name. The accepted type is the shape
// the decorator declares (`string` without one; see `:encrypted` below), plus `null`
// when the backing encrypted column allows it. A value that doesn't match the whole
// shape is a 400 from extractParams and fails every save's `declaredShape` validation.
//
// Column encryption is a Dream-app config in conf/dream.ts, distinct from the cookie
// encryption config in conf/app.ts (see controllers.md "Cookie Encryption"). The
// scaffold sets `encryption.columns.current` from `COLUMN_ENCRYPTION_KEY`; without it
// the getter/setter throw.
// Add an optional `legacy` key beside `current` to rotate keys (current is tried
// first, then legacy). Before dropping `legacy`, run
// `await Booking.reencryptEncryptedColumns()` for every model with encrypted
// properties, from the console or a script, in each environment once all its
// servers encrypt with the new `current`. Generate keys with
// `pnpm psy g:encryption-key`. After adding @deco.Encrypted() and its migration,
// run `pnpm psy sync` so the generated types list the plaintext property (e.g. `phone`)
// under the model's `virtualColumns`; until then it is not assignable in `.create()` /
// `UpdateableProperties`, and `tsc` reports `TS2353 ... 'phone' does not exist` even
// though the model declares the field.
//
// The raw encrypted column (`encryptedPhone`) has a setter that throws if you try
// to assign it directly — write through the plaintext property (`phone`) instead.
// The writers that bypass custom setters (`setAttribute(s)`, `updateAttributes`; see
// "Which writes run the setter" below) accept a value for `encryptedPhone` only when
// it is ciphertext the app's column keys decrypt, or `null`, and otherwise throw
// `DoNotSetEncryptedFieldsDirectly`. `setAttribute('phone', …)` neither encrypts nor
// stores the value — assign `phone` or use `setAttributes`.
//
// An @deco.Encrypted column is not queryable in a `where` clause. The plaintext
// property (`phone`) is virtual, not a DB column, so it isn't in the model's
// Whereable type — `where({ phone: ... })` is a TS2353 compile error. This is
// correct: the plaintext never exists in the database, and the stored ciphertext is
// non-deterministic (a fresh IV per write), so even matching the raw `encryptedPhone`
// column can't find a row by its plaintext value, and no single-statement
// compare-and-set `UPDATE ... WHERE` can filter on the value being replaced. For an
// existence/idempotency check, fetch candidate rows by their queryable columns and
// compare the decrypted property in memory. A true server-side equality lookup needs
// a separate deterministic (blind-index) column you maintain yourself; Dream does not
// add one.
//
// A column that needs both encryption and structured content uses the `:encrypted`
// type (which generates a `text` backing column), not `:jsonb`. JSONB earns its place
// by being queryable — GIN indexes, path operators, an index on `field->>'key'` — and
// ciphertext is opaque, so none of that survives; what's left is a value you can only
// read whole. The encrypted column carries structured content directly — Dream
// JSON-serializes the value on write and parses it on read, so the plaintext property
// round-trips objects and arrays as-is, with no model-layer parse/stringify. Declare
// the value's shape on the decorator — without `openapi` the property's shape is a
// string, so saving an object fails `declaredShape`:
//   @deco.Encrypted({ openapi: { type: 'object', properties: { petsAllowed: 'boolean' } } })
//   public houseRules: DreamColumn<Place, 'houseRules'>
// So the decision is whether the data warrants encryption at all: if it does,
// `:encrypted`; if not, it stays `jsonb` and keeps its query ergonomics.

// JSON - a json/jsonb column's shape, declared once on the model. Saves, extractParams,
// model-derived OpenAPI request bodies, serializers (plain .attribute) and the
// generated types all read it. This column stores a payment provider's webhook payload
// verbatim, so the shape names only the keys the app reads and pins nothing else: an
// object takes keys it doesn't declare, but every save fails `declaredShape` on a
// missing `required` key or a value outside an `enum`. Keys inside the value read back
// as stored — only the column name camelizes — so spell them as the provider does.
@deco.JSON({ type: 'object', properties: { charge_id: 'string', status: 'string' } })
public paymentWebhookPayload: DreamColumn<Booking, 'paymentWebhookPayload'>

// Virtual — accepted by create(), update(), and extractParams() but not stored directly in DB.
// Use getter/setter pairs to transform between the virtual and the actual DB column.
// Decorator goes on whichever accessor is declared first.
// Note the use of `DreamColumn<Place, 'grams'>` to specify the type of the
// getter return type and setter params because these types are simply
// mutations of what is in the database and the database is the source
// of truth for the type.
const GRAMS_PER_POUND = 453.592

@deco.Virtual(['number', 'null'])
public get pounds(): DreamColumn<Place, 'grams'> {
  const grams = this.getAttribute('grams')
  return grams === null ? null : grams / GRAMS_PER_POUND
}

public set pounds(pounds: DreamColumn<Place, 'grams'>) {
  this.setAttribute('grams', pounds === null ? null : pounds * GRAMS_PER_POUND)
}

// A nullable Virtual type is an array: ['string', 'null']
//
// Virtual getters and setters MUST be synchronous. Dream reads the getter as a
// plain attribute, not as a Promise. An async getter returns a Promise instead
// of the declared type, which silently breaks serialization and is invisible to
// `preloadFor`'s DSL introspection. If you need data that requires an `await`
// (a DB lookup, a remote URL, a cross-association walk), express it as a real
// association (@deco.HasOne / @deco.BelongsTo) and surface it via
// .delegatedAttribute(...) or .rendersOne(...) in the serializer — never via
// a virtual. For a value computed across a HasMany, see serializers.md,
// "preloadFor Integration".
//
// The type argument to @deco.Virtual(...) sets the OpenAPI shape wherever the
// attribute is surfaced in a serializer or model-derived OpenAPI request body,
// and it is the type extractParams enforces at runtime and in TypeScript. Just
// as a real column's OpenAPI shape is derived from the database schema, a
// virtual's shape is derived from the decorator's type argument.
// @deco.Virtual(['number', 'null']) produces and accepts a `number | null` shape
// in any serializer that exposes the attribute via .attribute('pounds') or
// .delegatedAttribute('foo', 'pounds'), and in requestBody.params when `pounds`
// is part of the accepted params. Don't pass an `openapi:` type to those
// serializer methods when surfacing a virtual — it overrides the auto-inferred
// shape and creates a place for the spec to drift when the virtual's declared
// type changes.

// STI - Single Table Inheritance child
@STI(Room)
export default class Bedroom extends Room { ... }
```

## Transforming a column on write

To normalize or clamp an *input* as it is written to a real column (lowercase an email, bound a number, coerce null), define a custom getter/setter pair on the model over the column's own name. Read through `getAttribute` and write through `setAttribute`: `setAttribute` writes the attribute bag directly and does **not** re-enter your setter, so it avoids the infinite recursion that `this.email = ...` inside the setter would cause.

```typescript
public get email(): DreamColumn<User, 'email'> {
  return this.getAttribute('email')
}

public set email(value: DreamColumn<User, 'email'>) {
  this.setAttribute('email', value === null ? null : value.toLowerCase())
}
```

This is distinct from `@deco.Virtual`: a virtual backs a property that is not a column (or maps to a differently-named one, like `pounds` → `grams` above), whereas here the accessors wrap the column under its own name. No decorator is needed — the model's accessor simply overrides the one Dream installs.

**Which writes run the setter.** Dream splits attribute assignment into two paths:

- `create()`, `update()`, `assignAttribute` / `assignAttributes`, and a plain `this.email = …` **run** your custom setter (`assignAttribute` is literally `this[attr] = value`).
- `setAttribute` / `setAttributes` (plural) **bypass** custom setters and write the bag raw — use these when you deliberately want the untransformed value, and `setAttribute` inside the setter body itself. `setAttributes` still runs the setter of a non-column key or a `json`/`jsonb` column.

So input arriving through `create` / `update` / extracted params is transformed, while internal hydration (loading a row from the DB) writes raw and is never double-transformed, `json`/`jsonb` columns aside.

A `{ skipHooks: true }` query update — `Booking.where(…).update(attrs, { skipHooks: true })` — never instantiates a model, so no setter runs at all: the attribute names go into the `UPDATE` as given and the transform is silently skipped. Naming an `@deco.Encrypted` column's backing column here throws unless the value is `null`. To update an encrypted column, use a path that instantiates the model — a plain query update, or `{ lock: true }` (with or without `skipHooks`) — and write through the encrypted property. The instance form, `instance.update(attrs, { skipHooks: true })`, is unaffected — it assigns through `assignAttributes`, so custom setters still run; `skipHooks` there means hooks, not setters.

## Creating and Updating

**Instantiation**: Use `ModelName.new()` to create an unpersisted model instance. `new ModelName()` does not work and will throw a type error.

```typescript
// Create in one call
const guest = await Guest.create({ email: 'baloo@bearbnb.com', name: 'Baloo' })

// Instantiate, assign, and save
const guest = Guest.new({ email: 'baloo@bearbnb.com' })
guest.name = 'Baloo'
await guest.save()

// Update in one call
await guest.update({ name: 'New Name' })

// Assign and save — equivalent to update
guest.name = 'New Name'
await guest.save()

// Assign and update — also valid (update persists any prior assignments too)
guest.name = 'New Name'
await guest.update({ email: 'paddington@bearbnb.com' })

// Skip lifecycle hooks — useful for bulk imports and historical data backfills
// where the new-record side effects shouldn't fire
await Guest.create({ email: 'imported@example.com' }, { skipHooks: true })
await guest.update({ name: 'Updated' }, { skipHooks: true })
```

`save()` and `update()` trigger the same lifecycle hooks and are largely interchangeable:
- `save()` persists all dirty attributes but does not accept attributes itself
- `update()` accepts attributes, applies them, and persists — it also persists any attributes previously assigned via `=`
- On an unpersisted instance (`Guest.new()`), both `save()` and `update({})` will create the record

Query-level updates run instance hooks by default: `Guest.where(...).update(attrs)`
iterates the matched records and calls instance `.update()` on each, so the cost is one
`UPDATE` per matched row. `{ skipHooks: true }` collapses that to one SQL statement, at the
price of the callback lifecycle — pay it only when the hooks carry no business logic that
applies to the attributes being written. See
[querying.md — Query-object methods](querying.md#query-object-methods) for when it is
warranted, and [locking.md](locking.md) for guarding a read-then-write.

## Passing associations: use the instance, not the foreign key

When you hold a model instance and are creating or updating a record with an association, or filtering a query by an association the record belongs to, pass the **instance** — never the foreign-key id (or id + type for a polymorphic association).

```typescript
// create / update
await Booking.create({ place, guest })          // not { placeId: place.id, guestId: guest.id }
await booking.update({ guest })                  // not { guestId: guest.id }

// filtering
await Booking.where({ place }).all()             // not { placeId: place.id }
await room.associationQuery('bookings', { and: { guest } })   // not { guestId: guest.id }

// polymorphic works the same way
await LocalizedText.where({ localizable: host }).first()      // not { localizableId: host.id }

// filtering by several instances at once — an array is accepted under an
// association key in query where/join-on-clauses (see note below)
await Booking.where({ place: places }).all()                  // place_id IN (...)
```

The instance form works the same **regardless of the association's shape** — polymorphic or not, and whether the model you pass is a plain model or an STI child. Dream reads the foreign-key value off the instance and, for a polymorphic association, the type discriminator from the instance's `referenceTypeString` (which resolves an STI child such as a `Bathroom` to its base, `'Room'`). One form covers every case, so the call site never has to know which case it is in.

**Filtering accepts an array of instances**, not just a single one — `where({ place: places })`, and likewise in `whereNot`/`whereAny` and the `and`/`andNot`/`andAny` of a join on-clause. A non-polymorphic key expands to a foreign-key `IN`; a polymorphic key groups the instances by type, turns each group into an id-`IN` plus type-match pair, and ORs the groups, so an id collision across types can never match the wrong row. This is query-only: `create`, `update`, and `findOrCreateBy` still take a single instance, because a list of parents is meaningless there.

Four reasons this is the rule, not a preference:

1. **Polymorphic filters are wrong without it.** `where({ localizableId: host.id })` constrains the id alone — it never sets `localizable_type`. With integer/serial primary keys a `Host` and a `Place` can share id `1`, so that query matches localized texts belonging to *both*. `where({ localizable: host })` adds `localizable_type = 'Host'` for you. (UUID keys hide the collision, but the id-only form is still incomplete.)
2. **STI type strings resolve correctly.** Creating or filtering through an STI child records/matches the base type (`'Room'`). A hand-written `localizableType: 'Bathroom'` matches nothing — and nothing at the call site warns you.
3. **Holding the instance means you loaded it.** The authorized way to obtain a record is to load it, usually through an association chain from `currentUser` that proves the current user may touch it. Passing the instance keeps that step in the code path; hand-assigning a raw id from a request param skips it.
4. **Factories create an orphan from an id.** Generated factories guard on the association (`host: attrs.host ?? (await createHost())`) with `...attrs` spread after, so `createHostPlace({ hostId: host.id })` creates a second Host and then overwrites `hostId` with the one passed — a stray row and an extra insert per call, silently.

In a **controller this is effectively absolute** (see [controllers.md — `extractParams`](controllers.md#extractparams)): an id or type that arrives in a param is untrusted, verifying it means loading the record through an authorized association chain, and once you have done that you hold the instance — so you use it. There is no path where you legitimately hold a verified id but not the instance.

**When the id form is correct** — only where you genuinely do not hold the instances, never "you hold them but prefer the id":

- An **array of ids** (bulk filter): `Booking.where({ placeId: placeIds })` where `placeIds` came from a prior query. (Use the plain array — `where({ col: [...] })` — not `ops.in([...])`.)
- **Background-job arguments**, which must serialize to Redis and therefore pass IDs, not instances — this is the deliberate opposite rule for the worker boundary ([workers.md](workers.md)), where the implementation method re-hydrates the model from the id.

Only `BelongsTo` associations are assignable through `create` / `update` params — the write path is the model holding the foreign key, so a `HasOne`/`HasMany` (including `through`) is neither in the param type nor accepted at runtime.

## Dirty Tracking

```typescript
const place = await Place.findOrFail(id) // name: 'Cozy Cabin'
place.name = 'Bear Den Lodge'

place.isDirty                            // true
place.willSaveChangeToAttribute('name')  // true
place.willSaveChangeToAttribute('style') // false
place.dirtyAttributes()                  // { name: 'Bear Den Lodge' } — pending values
place.changedAttributes()                // { name: 'Cozy Cabin' } — original values
```

In a validation or `Before*` hook, `this.willSaveChangeToAttribute('status')` tells whether this save changes `status`: `this.status` is the value being saved, `changedAttributes().status` is the value before the change, and `changes()` gives both as `{ was, now }`. To run a `Before*` hook only when a column changes, gate it with `ifChanging`, which on a create counts only the columns that were assigned.

Save's after hooks run once the snapshot has been refreshed, so there `willSaveChangeToAttribute` is `false` and `dirtyAttributes()` is empty; `savedChangeToAttribute(column)` and `changes()` report the last save, which after a create covers every column the insert returned, unassigned `null`s and database defaults included. To run an after hook only when a column changed, gate it with `ifChanged`, which is checked at the save itself and on a create counts only the columns that were assigned.

A persisted instance with nothing dirty issues no `UPDATE` on `save()` or `update()` and leaves `updatedAt` unstamped — `update({})`, or an `update()` assigning values equal to the current ones, is a no-op rather than a touch. A `DateTime` for the instant a column already holds is equal even as a new object in another zone, so assigning one dirties nothing and an `ifChanging` or `ifChanged` hook on that column doesn't run. Ungated before-save hooks and validations still run first, so a hook that dirties the record turns it back into a real write. The comparison is against the instance's own snapshot from its last load or save, not against the row currently in the database.

For an `@deco.Encrypted()` property, `dirtyAttributes()` and `changedAttributes()` report the persisted `encrypted<Name>` key, not the plaintext virtual property. `getAttribute('<plaintext>')` returns `undefined` — it isn't the decrypting accessor; `getAttribute('encrypted<Name>')` returns ciphertext. Read the decrypted value via the instance property (`instance.<plaintext>`) — see [Encrypted](#special-decorators) above.

## Batch Processing

```typescript
// Process records in batches (default batch size: 1000)
await Booking.findEach(async (booking) => {
  await booking.update({ processedAt: DateTime.now() })
})

// With custom batch size — callback first, options second
await Booking.findEach(async (booking) => { ... }, { batchSize: 100 })

// Pluck in batches
await Guest.pluckEach('email', async (email) => {
  await sendEmail(email)
})
```

`findEach` always iterates in ascending primary-key order and discards any `order` applied to the query — it visits each row `all()` returns exactly once via keyset pagination, which only holds over a stable, unique key. `Place.innerJoin('rooms').findEach(...)` visits each place once per room. If records must be visited in a particular order, load them with a regular ordered query instead of reaching for `findEach`.

## Find-or-Create and Upsert Methods

Dream provides four methods for finding or creating/updating records. Each takes a set of lookup attributes and an options object. None of these methods can be chained with other query methods.

### findOrCreateBy

Finds a record matching the given attributes, or creates one if none exists. Safe to use in transactions.

```typescript
const guest = await Guest.findOrCreateBy(
  { email: 'baloo@bearbnb.com' },
  { createWith: { name: 'Baloo' } }
)

// With a transaction
await ApplicationModel.transaction(async txn => {
  const guest = await Guest.txn(txn).findOrCreateBy(
    { email: 'baloo@bearbnb.com' },
    { createWith: { name: 'Baloo' } }
  )
})
```

`createWith` attributes are applied only when creating a new record. There is a race condition risk between the find and create steps — if concurrent requests could match the same lookup attributes, prefer `createOrFindBy`.

### createOrFindBy

Like `findOrCreateBy`, but attempts to create first. Relies on a **unique constraint** at the DB level to reject the create if a matching record already exists, then falls back to finding it. This avoids the race condition in `findOrCreateBy`. **Cannot be used in a transaction** (since it relies on the create failing at the DB level).

```typescript
// Requires a unique index on the lookup column(s)
const guest = await Guest.createOrFindBy(
  { email: 'baloo@bearbnb.com' },
  { createWith: { name: 'Baloo' } }
)
```

On the unique-violation fallback, `createOrFindBy` and `createOrUpdateBy` both re-find with that same first argument, so it must hold exactly the unique index's attributes and nothing more — an extra attribute narrows the lookup, and if the submitted value differs from the stored row the re-find comes back empty and `CreateOrFindByFailedToCreateAndFind` / `CreateOrUpdateByFailedToCreateAndUpdate` turns the duplicate case into a 500. Everything else goes in `createWith` — except a field carrying its own unique constraint: any unique violation lands in the same fallback, and the first argument can't identify the row that field collided with.

```typescript
// unique index on (place_id, guest_id, check_in_month)
const booking = await Booking.createOrFindBy(
  { place, guest, checkInMonth },
  { createWith: { nights: 3 } }
)
```

### updateOrCreateBy

Finds a record and updates it, or creates one if none exists. Functionally equivalent to an upsert, but runs as two queries. Safe to use in transactions. There is a race condition risk between the find and create steps — if concurrent requests could match the same lookup attributes, prefer `createOrUpdateBy`.

```typescript
const guest = await Guest.updateOrCreateBy(
  { email: 'baloo@bearbnb.com' },
  { with: { name: 'New Name' } }
)

// With a transaction
await ApplicationModel.transaction(async txn => {
  const guest = await Guest.txn(txn).updateOrCreateBy(
    { email: 'baloo@bearbnb.com' },
    { with: { name: 'New Name' } }
  )
})
```

### createOrUpdateBy

Like `updateOrCreateBy`, but attempts to create first. Relies on a **unique constraint** at the DB level to reject the create if a matching record already exists, then falls back to updating. This avoids the race condition in `updateOrCreateBy`. **Cannot be used in a transaction**.

```typescript
// Requires a unique index on the lookup column(s)
const guest = await Guest.createOrUpdateBy(
  { email: 'baloo@bearbnb.com' },
  { with: { name: 'New Name' } }
)
```

### Skipping hooks

All four methods run lifecycle hooks by default. Pass `skipHooks: true` to bypass them:

```typescript
const guest = await Guest.updateOrCreateBy(
  { email: 'baloo@bearbnb.com' },
  { with: { name: 'New Name' }, skipHooks: true }
)
```

### Which method to use

| Method | Order | Requires unique constraint | Transaction-safe | Use when |
|--------|-------|---------------------------|------------------|----------|
| `findOrCreateBy` | find, then create | No | Yes | Finding is the common case, creating is rare |
| `createOrFindBy` | create, then find | **Yes** | **No** | Concurrent requests may race on the same lookup |
| `updateOrCreateBy` | find, then upsert | No | Yes | Need to update existing or create new |
| `createOrUpdateBy` | create, then update | **Yes** | **No** | Concurrent requests may race on the same lookup |

Without a real unique index on the lookup attribute(s), `createOrFindBy`/`createOrUpdateBy` can silently insert duplicate rows — they only detect an existing record via a uniqueness violation on the insert, and have no lookup attributes indexed to violate.

On a `@SoftDelete()` model, `undestroy: true` restores a deleted match instead of creating a new record. Use it with the two find-first methods; where requests may race, back the lookup with a partial unique index: see [Restore](soft-delete.md#restore-undestroy).

## Transactions

Start a transaction with `ApplicationModel.transaction(async (txn) => { ... })`. If the callback throws, the entire transaction rolls back.

Open one only when a set of writes must land together or not at all — a `Place` and the `Room`s created with it, a `Booking` and the row recording its payment. A single write never needs one, and neither does a set whose partial application the application can recover from.

**Every model operation inside a transaction must be explicitly bound via `.txn(txn)`.** This includes creates, updates, destroys, queries, association operations — everything. If you forget `.txn(txn)`, the operation runs outside the transaction and won't roll back on failure.

On a `@deco.Sortable` model the omission is worse than a lost rollback. A sortable write computes its position under a lock on its sort scope, so an unbound `room.destroy()` inside a transaction that has already created, moved or destroyed another `Room` of the same `Place` opens a second transaction on another connection and waits on a lock the enclosing transaction is holding. Only one side is waiting, so Postgres's deadlock detector never sees it: the call hangs until `sortableScopeLockTimeout` expires, then throws `SortableScopeLockWaitTimedOut`. That error advises retrying; a retry cannot help here — add the missing `.txn(txn)`.

Binding every write correctly leaves a second cost. A sortable write holds the lock on its sort scope until the transaction commits, and nothing releases them along the way, so a transaction that writes `Room`s across many `Place`s holds one lock per place at once. Advisory locks come from a table the whole Postgres cluster shares, so exhausting it fails other connections' transactions with `out of shared memory` — the symptom lands away from the code that caused it. Keep the transaction to the writes that must land together; a loop whose sortable writes span many `Place` scopes is not one of them, and atomicity across the loop is what narrowing it costs. A re-run after a later iteration fails must skip what already committed. Inside a transaction you did not open, every write still binds to that `txn` — breaking one out is the hang above.

```typescript
await ApplicationModel.transaction(async (txn) => {
  const place = await Place.txn(txn).create({ host, name: 'Honey Hollow' })
  await place.txn(txn).createAssociation('localizedTexts', { locale: 'es-ES', title: 'Honey Hollow' })

  // Queries also need .txn(txn) to see uncommitted data
  const found = await Place.txn(txn).findBy({ name: 'Honey Hollow' })
})
```

**`instance.txn(txn).update(attrs)` mutates that same in-memory instance** — it assigns the attributes to the instance before saving, exactly like non-txn `instance.update()`. So the caller's reference is current after the call and can be handed onward (to a service, a serializer) without re-querying. The catch: only *that* instance is updated. If a helper loaded a *different* instance of the same row (e.g. `Place.txn(txn).findBy(...)`) and updated it, the caller's original instance is now stale; `await original.txn(txn).reload()` before reading from it — an unbound `reload()` cannot see the transaction's uncommitted write.

### Optional transaction participation with `.txn(null)`

`.txn()` accepts `null` as well as a `DreamTransaction`. When `null` is passed, the operation runs without a transaction — it's a no-op. This lets methods that _optionally_ participate in a transaction use a single code path instead of branching:

```typescript
async function doWork(place: Place, txn: DreamTransaction<ApplicationModel> | null = null) {
  // No if/else needed — .txn(null) is a no-op
  await place.txn(txn).update({ name: 'Honey Hollow' })
  await place.txn(txn).createAssociation('localizedTexts', { locale: 'es-ES', title: 'Honey Hollow' })
}

// Call with a transaction
await ApplicationModel.transaction(async txn => {
  await doWork(place, txn)
})

// Call without — works the same, just no transaction wrapping
await doWork(place)
```

`Model.txn(null)` works the same way.

**Restrictions inside transactions:** Methods that rely on unique-constraint violations to function (`createOrFindBy`, `createOrUpdateBy`) cannot be used inside a transaction. Use their transaction-safe counterparts (`findOrCreateBy`, `updateOrCreateBy`) instead. See the [find-or-create methods](#find-or-create-and-upsert-methods) table for details.

**Background jobs and transactions:** When queuing background work from a Dream lifecycle hook, always use the `Commit` variant of the hook (e.g., `@deco.AfterCreateCommit` instead of `@deco.AfterCreate`). This applies to backgrounded services, model instance backgrounding, and indirect helper methods that enqueue jobs. Regular hooks run before an enclosing transaction commits, so the worker may execute before the commit and either miss a newly-created row or read stale persisted data after an update. This also applies to imperative `background()` calls from services with a `txn` parameter — see [workers.md](workers.md) for both forms.

**What goes inside `ApplicationModel.transaction(...)` is database writes only.** HTTP fetches, S3 / object-storage uploads, sending email, calling third-party APIs, file I/O, sleeps, and any other non-DB work belong outside the transaction.

Holding an open transaction across long-running I/O has three failure modes:

1. **Connection pool starvation.** A long-running txn pins a Postgres connection. Other requests block waiting for a free connection.
2. **Vacuum interference.** Open transactions hold the horizon for vacuum, preventing dead-tuple cleanup on hot tables until the txn closes.
3. **BullMQ race exposure.** If work inside the txn enqueues background jobs, workers dequeue immediately and race the commit.

**Do the external I/O *before* the transaction**, then record the result in a tight transaction at the end. If you invert this — commit first, then do the I/O — and the I/O fails, the database will claim work happened that actually didn't, and you have to write reconciliation code to find and recover those records.

```typescript
// WRONG — long-running I/O inside the txn
await ApplicationModel.transaction(async txn => {
  for (const record of records) {
    const place = await Place.txn(txn).create({ ... })
    await fetch(record.photoUrl)                          // ← network I/O
    await s3.send(new PutObjectCommand({ ... }))          // ← network I/O
  }
})

// ALSO WRONG — DB says the work happened, but if the I/O fails, external state is missing
const created: Place[] = []
await ApplicationModel.transaction(async txn => {
  for (const record of records) {
    created.push(await Place.txn(txn).create({ ... }))
  }
})
for (const place of created) {
  await s3.send(new PutObjectCommand({ ... }))  // ← if this fails, the DB row is orphaned
}

// RIGHT — do the I/O first, then record the result in a single fast transaction
const prepared: Array<{ record: Record; bucketPath: string }> = []
for (const record of records) {
  const buffer = await (await fetch(record.photoUrl)).arrayBuffer()
  const bucketPath = PlacePhotoMediaService.objectKey(host, record)
  await s3.send(new PutObjectCommand({ Bucket, Key: bucketPath, Body: Buffer.from(buffer) }))
  prepared.push({ record, bucketPath })
}

await ApplicationModel.transaction(async txn => {
  for (const { record, bucketPath } of prepared) {
    await Place.txn(txn).create({ ...record, bucketPath })
  }
})
```

If the I/O phase fails partway, nothing is in the database and the caller can safely retry. The transaction at the end is short, predictable, and never held open across network round-trips. If a later failure requires cleanup, orphaned S3 objects are cheaper to reconcile than orphaned DB rows pointing at nothing.

## Replica Safety (`@ReplicaSafe`)

`@ReplicaSafe()` is a class decorator that opts a model into reading from a read replica when one is configured (see [deploying.md — Read Replicas](deploying.md#read-replicas) for the connection config). Without it, the model's queries read the primary unless a call asks for `.connection('replica')` (below):

```typescript
@ReplicaSafe()
export default class Place extends ApplicationModel { ... }
```

Mark a model `@ReplicaSafe()` when the *bulk* of its read traffic can tolerate slightly stale data (replica lag) — don't rule it out just because *some* code path reads it right after a write. The narrower path can force `.connection('primary')` explicitly (see below); the model itself should be marked by its dominant traffic pattern.

**Worked example.** In BearBnB, `Place`, `Room`, and `LocalizedText` are read constantly by the public-facing `V1::Visitor::PlacesController` — that's the bulk of the app's read traffic, and a visitor browsing listings tolerates a few seconds of staleness without issue. That makes all three excellent `@ReplicaSafe()` candidates. But `V1::Hosts::PlacesController` and `V1::Hosts::Places::RoomsController` — where a host creates or edits their own listing and expects to see the change reflected immediately — call `.connection('primary')` on the `show`/`update` actions that read back what the host just wrote, so the host never sees a stale pre-edit version. Mark the model for its dominant (visitor) traffic; handle the narrower (host, read-your-own-write) traffic explicitly at the call site.

**Only `select` queries are ever eligible for the replica.** `create`, `update`, and `destroy` always run against the primary, regardless of `@ReplicaSafe()` — there is no such thing as a replica write. Being inside `ApplicationModel.transaction(...)` also forces every query to the primary, `@ReplicaSafe()` or not, since a transaction is inherently a primary-only construct.

**Joining a non-`@ReplicaSafe()` model falls back to primary.** `innerJoin`, `leftJoin`, and `leftJoinPreload` (which is `leftJoin` under the hood) track every model class joined into the query, and the query only reaches the replica if the base model **and every joined model** are `@ReplicaSafe()`. One non-`@ReplicaSafe()` model anywhere in the join graph sends the whole query to primary:

```typescript
// Room is @ReplicaSafe(), Booking is not.
await Room.innerJoin('bookings').all()   // primary — Booking isn't ReplicaSafe
await Room.all()                          // replica — Room alone is ReplicaSafe
```

`preload` (and `preloadFor`) is different: it runs the base query and each preloaded association as **separate** queries, so a `@ReplicaSafe()` base model still reaches the replica even when a preloaded association isn't.

**Override per call with `.connection('primary' | 'replica')`.** Use this when a specific call needs different routing than the model's default — e.g., a `@ReplicaSafe()` model read immediately after a write in the same action, where replica lag could return stale data:

```typescript
const place = await Place.create({ ... })
// Force primary for a read that must see the write just made, even though
// Place is @ReplicaSafe() and would otherwise be eligible for the replica.
const fresh = await Place.connection('primary').findOrFail(place.id)
```

`.connection(...)` is available on `Model`, on any query object, and on `LoadBuilder` (`.load(...).connection(...)`). It has no effect inside a transaction — primary is forced regardless.

## Date/Time

**NEVER use JavaScript `Date`. Always use Dream's `DateTime`, `CalendarDate`, `ClockTime`, and `ClockTimeTz` classes.**

```typescript
import { CalendarDate, ClockTime, ClockTimeTz, DateTime } from '@rvoh/dream'

// DateTime for timestamp columns
const now = DateTime.now()
const specific = DateTime.fromISO('2024-01-15T10:30:00')
const future = now.plus({ days: 7, hours: 3 })

// CalendarDate for date-only columns
const today = CalendarDate.today({ zone: 'America/New_York' })
const birthday = CalendarDate.fromISO('1990-05-15')
const nextWeek = today.plus({ days: 7 })

// ClockTime for time-of-day columns WITHOUT a time zone (e.g. business hours)
const opensAt = ClockTime.fromISO('09:30:00')

// ClockTimeTz for time-of-day columns WITH a time zone
const callWindowStart = ClockTimeTz.fromISO('14:00:00-05:00')
```

Each Postgres date/time column type maps to one Dream class, and `pnpm psy sync` regenerates the column types `DreamColumn<Model, '...'>` reads, so it resolves to the right class automatically:

| Postgres column type | Dream class |
|---|---|
| `timestamp`, `timestamptz` | `DateTime` |
| `date` | `CalendarDate` |
| `time` (TIME WITHOUT TIME ZONE) | `ClockTime` |
| `timetz` (TIME WITH TIME ZONE) | `ClockTimeTz` |

A `ClockTimeTz` comes back from the database converted to UTC: the `callWindowStart` above, saved and reloaded, reads 19:00 UTC. These four classes are what `castParam` / `extractParams` return for date/time params and columns, and what Dream hydrates from the database — so any code touching those values already holds them; there is never a JS `Date` to reach for in the first place.

These classes carry **microsecond precision** — unusual for a TypeScript framework, and worth knowing: the fractional second is six digits (first three milliseconds, next three microseconds). Microseconds are preserved when a value is supplied via the API (`fromISO`, etc.) or hydrated from the database. `.now()` is backed by JavaScript `Date` and is therefore millisecond-only *at the moment of creation*; if you need sub-millisecond values, set them explicitly via `plus` / `set` after construction.

### Parsers throw on invalid input — all four classes

Every parser on every one of these classes — `fromISO`, `fromSQL`, `fromFormat`, `fromObject` — **throws on unparsable or calendar-impossible input** rather than returning a value or a null-ish sentinel. There is no "invalid instance" to inspect: `DateTime.fromISO('garbage')` throws immediately, so the probe idiom `if (!DateTime.fromISO(v).toISODate()) …` never reaches its guard. The thrown error is class-specific, all exported from `@rvoh/dream/errors`:

| Class | Error thrown |
|---|---|
| `DateTime` | `InvalidDateTime` |
| `CalendarDate` | `InvalidCalendarDate` |
| `ClockTime` | `InvalidClockTime` |
| `ClockTimeTz` | `InvalidClockTimeTz` |

A calendar-clean-but-impossible string (`'2026-02-31'`) throws just like `'garbage'` does. To validate an untrusted date string (an LLM-emitted value), just parse it and catch the specific error:

```typescript
import { DateTime } from '@rvoh/dream'
import { InvalidDateTime } from '@rvoh/dream/errors'

function parseISODateOrNull(v: string): DateTime | null {
  try {
    return DateTime.fromISO(v)
  } catch (e) {
    if (e instanceof InvalidDateTime) return null
    throw e
  }
}
```

Catch only the specific parse error you expect, not every error. Left unguarded, an unparsable date reaching `fromISO` becomes an uncaught 500 the first time real untrusted input arrives.
