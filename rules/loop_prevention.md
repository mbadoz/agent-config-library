# Rule: Loop Prevention
If a terminal command, API call, or test fails 3 times consecutively with the same (or similar) error:
1. **STOP** immediately. Do not try a 4th time.
2. Output a report: `POSTMORTEM.md` explaining:
   - What failed.
   - What 3 attempts were made.
   - Why they failed.
3. Ask the user for a "Manual Handoff" or new instructions.
