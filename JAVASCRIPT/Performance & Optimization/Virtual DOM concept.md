- Framework keeps a lightweight tree; on state change it **diffs** against previous tree and applies minimal DOM mutations.
- **Why it helps:** DOM ops are expensive; batching + diffing cuts work.
- **Where you lose:** unnecessary re-renders, unstable keys, rebuilding large lists.

**Tactics (React examples, but apply broadly):**
- **Stable keys** for lists; avoid index as key when items reorder.
- **Memoization:** `React.memo`, `useMemo`, `useCallback` for pure components/expensive calculations.
- **Split state** so updates don’t ripple through huge subtrees.
- **Window large lists** (`react-window`, `react-virtual`) → render ~20 rows, not 20k.
- **Batch updates** (modern frameworks do this automatically); for low-priority UI use `startTransition`.