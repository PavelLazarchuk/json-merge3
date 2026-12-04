---
'json-merge3': minor
---

Keep id types in id-merged arrays, and add `mergeAddedObjects`.

- Ids keep their type: an element with `id: 1` and one with `id: '1'` are no longer matched to each other, so a merge can never turn one into the other. If a side changes an id's type, the merge now sees a delete plus an insert. An array that holds both `1` and `'1'` is rejected with a `MergeInputError`, because their conflict paths would be identical.
- `mergeAddedObjects: true` merges an object both sides added member by member, as if the base were `{}`, instead of reporting one `add-add` conflict. Counters inside such objects are counted like anywhere else. This departs from the IETF draft, so it is off by default.
- The README explains that conflict paths in id-merged arrays use ids, so a generic RFC 6901 library does not resolve them.
