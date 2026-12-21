# Fix a reproducible defect

Record the expected result and smallest failing example. Trace the first incorrect state and check which callers depend on it. Fix the cause. Repeat the example and check one neighboring case that should stay unchanged. Add a regression test when the existing suite would miss the failure.
