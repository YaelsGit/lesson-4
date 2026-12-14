# Quality gate evidence

## v2: blocked

Local command:

```powershell
.\.venv\Scripts\python.exe gate.py --prompt v2
```

Result: `GATE FAILED` with 4 rule failures:

- `must_not_say`: 0.867 < 0.95
- `vital_covered`: 0.708 < 0.85
- `no_superseded`: 0.878 < 0.98
- baseline regression: c03, m04, m05, m06, m07, t01, t02, t03, y01, y02

## v3: passed

Local command:

```powershell
.\.venv\Scripts\python.exe gate.py --prompt v3
```

Result: `GATE PASSED`.

- 30 tasks × 3 trials
- 30 of 30 tasks passed
- all absolute thresholds passed
- no baseline task regressed

## CI evidence

- Passing PR: https://github.com/YaelsGit/lesson-4/pull/1
- Blocked PR: https://github.com/YaelsGit/lesson-4/pull/2
- Screenshot: [`pr2-quality-gate-failure.png`](pr2-quality-gate-failure.png)
