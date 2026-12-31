# json-merge3

## 1.1.1

### Patch Changes

- 342e479: The development toolchain moves to Vitest 5, tsup 9, size-limit 14 and Changesets 3, with minor updates across ESLint, Prettier and typescript-eslint. TypeScript stays on 6.0 because typescript-eslint does not support 6.1 and later yet.
  
  npm audit reports no vulnerabilities.

## 1.1.0

### Minor Changes

- 8e97109: Keep id types in id-merged arrays, and add `mergeAddedObjects`.

    - Ids keep their type: an element with `id: 1` and one with `id: '1'` are no longer matched to each other, so a merge can never turn one into the other. If a side changes an id's type, the merge now sees a delete plus an insert. An array that holds both `1` and `'1'` is rejected with a `MergeInputError`, because their conflict paths would be identical.
    - `mergeAddedObjects: true` merges an object both sides added member by member, as if the base were `{}`, instead of reporting one `add-add` conflict. Counters inside such objects are counted like anywhere else. This departs from the IETF draft, so it is off by default.
    - The README explains that conflict paths in id-merged arrays use ids, so a generic RFC 6901 library does not resolve them.

## 1.0.2

### Patch Changes

- 2ec3ee7: Fix `counter` dropping one of two identical increments, and reject malformed pattern options

    - A `counter` strategy now adds both deltas when both sides made the same change: `10 → 11` on both sides merges to `12`, not `11`. This also holds for counters nested in objects or id-merged arrays that both sides changed identically. The settled change is listed in `result.resolved`.
    - `options.arrays` and `options.strategies` that are not an object — `null`, an array, a string — now throw `options.arrays: expected an object of path patterns` instead of a `Cannot convert undefined or null to object` or a misleading JSON Pointer error.

## 1.0.1

### Patch Changes

- 7ef1ea0: Add npm version and downloads badges to the README.

## 1.0.0

### Major Changes

- Initial release.
- TypeScript support.
- Documentation.
