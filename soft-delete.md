# Soft Delete

The `@SoftDelete()` decorator enables a model to be hidden from all queries without being deleted from the database.

When a `@SoftDelete` model is destroyed, Dream sets the `deletedAt` column instead of removing the row. A [default scope](models.md#default-scopes) named `dream:SoftDelete` is automatically applied to hide records where `deletedAt` is not null.

**Don't hand-roll a deactivate/delete mechanism.** When you need "removed but recoverable / auditable" semantics, that is exactly what `@SoftDelete()` provides — and generators apply it by default, so a custom `removed`/`isDeleted`/`deactivatedAt` column is almost always redundant and fights the lifecycle (your column won't be honored by `destroy()`/`undestroy()`, the `dream:SoftDelete` default scope, or `dependent: 'destroy'` cascades). A domain status flag is only warranted when it means something *other than* deletion — e.g. an `active` flag that means "currently bookable" while the row is still a live, queryable record. If the flag's real meaning is "this record is gone," delete the flag and use `@SoftDelete`.

## Setup

The `g:resource` and `g:model` generators automatically include `@SoftDelete()` and a `deleted_at` column. **STI children never receive `@SoftDelete()`** — soft delete is enforced at the STI parent level, and `g:sti-child` does not accept `--no-soft-delete`. The setup below is only needed when adding soft delete to an existing model that was generated with `--no-soft-delete`, or to an STI parent that was originally created without it.

### 1. Add a `deletedAt` column

```bash
pnpm psy g:migration add-deleted-at-to-places deleted_at:datetime:optional
pnpm psy db:migrate
```

### 2. Apply the decorator

```typescript
import { Decorators, SoftDelete } from '@rvoh/dream'
import { DreamColumn } from '@rvoh/dream/types'

const deco = new Decorators<typeof Place>()

@SoftDelete()
export default class Place extends ApplicationModel {
  public override get table() {
    return 'places' as const
  }

  public id: DreamColumn<Place, 'id'>
  public name: DreamColumn<Place, 'name'>
  public deletedAt: DreamColumn<Place, 'deletedAt'>
  public createdAt: DreamColumn<Place, 'createdAt'>
  public updatedAt: DreamColumn<Place, 'updatedAt'>
}
```

### 3. Run sync

```bash
pnpm psy sync
```

The decorator is what `sync` records: it regenerates `src/types/dream.ts` with the model's default scopes, which is where `removeDefaultScope('dream:SoftDelete')` gets its type.

### Foreign key constraints

When using soft delete, use the default `restrict` foreign key constraint (not `cascade`). A soft delete only sets `deleted_at`, so neither constraint fires on it: `restrict` refuses a `reallyDestroy()` of a parent that still has children, but accepts a new child of a soft-deleted parent, and that child's required `BelongsTo` [throws on access](models.md#a-required-belongsto-is-a-two-way-non-nullable-contract):

```typescript
await db.schema
  .createTable('rooms')
  .addColumn('id', 'bigint', col => col.primaryKey().generatedByDefaultAsIdentity())
  .addColumn('place_id', 'bigint', col =>
    col.references('places.id').onDelete('restrict').notNull()
  )
  .execute()
```

### Natural-key unique indexes

When you add `@SoftDelete()` to a model that has a **unique index on a natural key** — a slug, a code, a `(host_id, name)` pair, anything other than the primary key — migrate that index to a **partial** unique index with `WHERE deleted_at IS NULL`. Soft-deleted rows stay in the table, so a plain unique index keeps reserving the natural key after deletion, blocking a new live row that reuses it.

```typescript
import { sql, type SqlBool } from 'kysely'

// Replace the full unique index with one that only constrains live rows.
await db.schema.dropIndex('places_slug_unique').execute()

await db.schema
  .createIndex('places_slug_unique')
  .unique()
  .on('places')
  .column('slug')
  .where(sql<SqlBool>`deleted_at IS NULL`)
  .execute()
```

Without the predicate, soft-deleting a Place with `slug: 'cozy-cabin'` and then creating a new one with the same slug fails on the unique constraint, even though no *live* row holds it. The `sql<SqlBool>` cast on the predicate is required (see [migrations.md](migrations.md#alter-table)). One consequence to expect: `undestroy()` can now fail if a live row claimed the natural key while the row was soft-deleted — restoring would create two live rows with the same key, which the partial index correctly rejects.

### Sortable position columns

When you add `@SoftDelete()` to a model that also has `@deco.Sortable()` (see [models.md](models.md#special-decorators)), make the position column nullable. Soft-deleting a record sets every `@Sortable` field's position column to `null` in the same `UPDATE` as `deletedAt`, clearing the record's slot in its sortable scope. A `NOT NULL` position column throws a not-null violation — including when the sortable model is only a `dependent: 'destroy'` cascade target of a parent being destroyed, not just on a direct `destroy()` call.

`undestroy()` sets the position column back to `MAX(position) + 1` within its sortable scope, in the same `UPDATE` that clears `deletedAt` — the record is re-appended to the *end* of its sortable scope, not restored to its original position. A caller that needs the original ordering back (e.g. a `Room` undestroyed within a `Place`) must re-position it explicitly after undestroying.

## Destroying and Restoring

### Soft delete (default)

Calling `destroy()` on a `@SoftDelete` model sets `deletedAt` to the current timestamp:

```typescript
const place = await Place.findOrFail(id)
await place.destroy()
// place.deletedAt is now set; row still exists in the database
```

**Soft-delete through Dream: `place.destroy()` for one record, `Place.where({ id: placeIds }).destroy()` for a set.** A data repair that soft-deletes rows is a [one-off command](console.md#running-a-one-off-job-in-a-deployed-environment) calling `destroy()`, not a migration, where a model write runs outside the migration's transaction. Only `destroy()` does a soft delete's own work, such as destroy hooks, the `dependent: 'destroy'` cascade, and clearing `@Sortable` positions. Setting `deletedAt` any other way — raw SQL, a query-level `update`, an instance `update({ deletedAt })` with or without `skipHooks` — still hides the row, so it looks like it worked. On a `@Sortable` model such as `Room`, the hidden row keeps its position, and a later write that puts a live `Room` in that slot (destroying a lower-positioned one, or creating one at the end) fails at `COMMIT` with a `23505` duplicate-key error.

### Restore (undestroy)

Soft-deleted records can be restored with `undestroy()`, which sets `deletedAt` back to null:

```typescript
// Must bypass the SoftDelete scope to find the record
const place = await Place.removeDefaultScope('dream:SoftDelete').findOrFail(id)
await place.undestroy()
// place.deletedAt is now null; record is visible again in normal queries
```

Associations can be restored with `undestroyAssociation()`:

```typescript
await place.undestroyAssociation('rooms')
```

Query-level undestroy is also available — it removes the soft-delete scope itself:

```typescript
await Place.where({ id }).undestroy()
```

To restore a record by its natural key, or create it when there is none, pass `undestroy: true` to `updateOrCreateBy` or `findOrCreateBy`:

```typescript
const place = await Place.updateOrCreateBy(
  { slug: 'cozy-cabin' },
  { with: { name: 'Cozy Cabin' }, undestroy: true }
)
```

A live match always wins; with none, the most recently deleted match is restored as `undestroy()` does it, cascade included. `updateOrCreateBy` then saves `with` onto it, while `findOrCreateBy` returns it with its old values and ignores `createWith`.

Use these two even where requests may race. `createOrFindBy` and `createOrUpdateBy` take the option too, but restore only when their insert collides. Under the [partial unique index](#natural-key-unique-indexes) a soft-deleted row never collides, so they silently create a second record and leave the old one deleted. That index also covers the race: the losing insert fails with a unique violation, a `500` unless [caught](controllers.md#409-from-a-database-constraint), instead of adding a duplicate.

### Permanent delete (reallyDestroy)

To permanently remove the row from the database:

```typescript
await place.reallyDestroy()
```

For associations:

```typescript
await place.reallyDestroyAssociation('rooms')
await place.reallyDestroyAssociation('rooms', { and: { name: 'my room' } })
```

`reallyDestroy()` cascades through this record's `dependent: 'destroy'` associations, hard-deleting each one (depth-first, children before the parent) rather than soft-deleting it — and it bypasses the `dream:SoftDelete` default scope while loading that cascade, so children already soft-deleted are loaded and hard-deleted too. A `restrict`-FK child that isn't reachable through a `dependent: 'destroy'` association is never loaded or touched by the cascade: if such a row still references the parent, `reallyDestroy()` throws a foreign-key violation rather than deleting it.

The query form selects under the model's default scopes, `dream:SoftDelete` among them — the bypass just described governs which *children* the cascade loads, not which records the query selects. So `Place.where({ ... }).reallyDestroy()` matches only live rows: a prune over already-soft-deleted rows returns `0` and deletes nothing, with no error. Remove the scope to select them:

```typescript
await Place.removeDefaultScope('dream:SoftDelete')
  .where({ deletedAt: ops.lessThan(DateTime.now().minus({ days: 30 })) })
  .reallyDestroy()
```

The query forms of `destroy()` and `reallyDestroy()` accept `{ lock: true }`, which makes the
destroy a guarded (compare-and-set) removal. That is a concurrency concern rather than a
soft-delete one — see [locking.md](locking.md).

## Cascading

Both `destroy()` and `undestroy()` cascade through associations declared with `dependent: 'destroy'`.

**CRITICAL: Every model in a `dependent: 'destroy'` chain MUST also have `@SoftDelete()`, or those associated records will be permanently deleted when the parent is destroyed.** Dream does not check this for you — if a `dependent: 'destroy'` association points to a model without `@SoftDelete`, calling `destroy()` on the parent will irreversibly delete those associated records from the database.

```typescript
@SoftDelete()
export default class Place extends ApplicationModel {
  // Room MUST also have @SoftDelete(), or rooms will be permanently deleted
  @deco.HasMany('Room', { dependent: 'destroy' })
  public rooms: Room[]

  // HostPlace MUST also have @SoftDelete()
  @deco.HasMany('HostPlace', { dependent: 'destroy' })
  public hostPlaces: HostPlace[]
}
```

```typescript
// Soft-deletes the place AND cascades soft-delete to rooms and hostPlaces
await place.destroy()

// Hidden from normal queries
await Room.where({ place }).count() // 0

// Still in the database
await Room.removeDefaultScope('dream:SoftDelete').where({ place }).count() // 3

// Undestroy also cascades — restores the place AND its rooms and hostPlaces
await place.undestroy()
await Room.where({ place }).count() // 3
```

The `undestroy()` cascade restores every soft-deleted `dependent: 'destroy'` record it reaches, not only the ones the parent's `destroy()` removed: a `Room` the host deleted before its `Place` was destroyed comes back with the place. `place.undestroy({ cascade: false })` restores the place alone.

## Querying Soft-Deleted Records

The `@SoftDelete` decorator adds a default scope (`dream:SoftDelete`) that filters out records where `deletedAt` is not null. To include soft-deleted records, remove that scope by name — see [removing default scopes](models.md#removing-default-scopes) for what a blanket removal costs:

```typescript
await Place.removeDefaultScope('dream:SoftDelete').where({ style: 'cabin' }).all()
await user.associationQuery('places').removeDefaultScope('dream:SoftDelete').all()
await Place.removeDefaultScope('dream:SoftDelete').findOrFail(id)
```

## STI and SoftDelete

`@SoftDelete()` must be applied to the **STI parent**, not to STI children. When an STI parent has `@SoftDelete`, all children inherit it. STI children have their own default scope (`dream:STI`) in addition to the inherited `dream:SoftDelete` scope.

## Testing Soft Delete

```typescript
describe('Place', () => {
  describe('soft delete', () => {
    it('soft deletes the record', async () => {
      const place = await createPlace()
      await place.destroy()
      expect(await Place.where({ id: place.id }).exists()).toBe(false)
      expect(await Place.removeDefaultScope('dream:SoftDelete').where({ id: place.id }).exists()).toBe(true)
    })

    it('cascades soft delete to dependent associations', async () => {
      const place = await createPlace()
      const room = await createBedroom({ place })

      await place.destroy()

      expect(await Room.where({ id: room.id }).exists()).toBe(false)
      expect(await Room.removeDefaultScope('dream:SoftDelete').where({ id: room.id }).exists()).toBe(true)
    })
  })
})
```
