# longest-common-subsequence

Calculates the longest sequence of characters that appear in the same relative order in two strings.

```js
import { longestCommonSubsequence } from './src/index.js';

const result = longestCommonSubsequence('AGGTAB', 'GXTXAYB');
console.log(result); // "GTAB"
```

## Why

This library exists for code that needs to compare two short-to-medium strings and reason about their shared structure — diff highlights, similarity heuristics, duplicate detection. The implementation is the textbook dynamic programming algorithm: O(m*n) time, O(m*n) space, with a full backtracking pass to reconstruct the subsequence itself rather than just its length.

## Edge cases

When several subsequences tie for the longest length, only one is returned. The backtrack favours the first string, so the choice is deterministic rather than arbitrary. Inputs are required to be strings; any other type throws a `TypeError`.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

