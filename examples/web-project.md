<!-- project-handoff:begin -->
# Project handoff · Search filters

Baseline — branch `fix/filter-history`, commit `3ac820b`. The filter component has local edits. The history test is untracked.

## 1. Goal and requirements

A reader filters the book list to “Available”, opens a book, then presses Back. The checkbox, address bar, and results should all show the same filter.

## 2. Completed work

Applying the filter adds `?available=1` to the URL. Loading that address directly restores the checkbox and filters the list. Browser navigation still needs attention.

## 3. Key files

- `src/filters.ts` defines `readFilters` and `applyFilters`.
- `src/catalog.ts` wires navigation events to the results view.
- `tests/filter-history.test.ts` exercises Back after opening a book.

## 4. Decisions and reasons

The URL owns the filter state so that sharing a link and using browser history follow the same rules. Both paths should use the existing parser.

## 5. Verification

- **Passed** · The last `npm run test:unit` run reported 12 passing checks, including direct URL parsing.
- **Failed** · In a manual Back check the address still contained `available=1`, but the checkbox cleared.
- **Unverified** · The new history test has not run. Forward navigation has not been checked.

## 6. Problems and attempts

Reapplying filters on initial page load fixed a refresh, but did not fix Back. No evidence yet that the navigation handler runs on history changes.

## 7. Constraints

Keep existing shared URLs valid. Do not replace the untracked test or add a second state store.

## 8. Next actions

1. Check the current navigation handler and run the local history test if available. Confirm whether Back restores the URL but misses the view update.
2. If it still fails, route history changes through the existing parser. Check Back and Forward twice. The checkbox and results should match the URL without adding a new history entry.
<!-- project-handoff:end -->
