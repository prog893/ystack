# Regression tests

Every reported defect lands here first as a failing test. The fix follows on the same branch.

## Adding one

1. Name the file `YYYY-MM-DD-<slug>.<test extension>`. Use the date of the report; the slug names the symptom in a few words.
2. Start the file with this header:

   ```
   Reported: YYYY-MM-DD.
   Symptom: <what was seen, in one impersonal sentence>.
   Surface: <the screen, command, endpoint or rule where it shows>.
   ```

   Once it is fixed, add the commit to the first line: `Reported: YYYY-MM-DD (fixed in <sha>).`
3. Run the test on the code from before the fix and see it fail for the reported reason. Then fix the code and see it pass.
4. Keep the test small and deterministic: fixed seeds and inputs, no timing races, no network unless that is what the test is about.

If an existing test already pins the defect, do not duplicate it. Add a row below that points at it.

A defect that only shows on the owner's hardware may use a local check as its failing test (see AGENTS.md, Checks that need the owner's machine). Give it the same header and add a row below.

## Index

| Reported | Symptom | Test |
| --- | --- | --- |
