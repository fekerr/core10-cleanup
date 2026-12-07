# core10-cleanup

Automated disk cleanup for core10 (Windows 10): archive OneDrive-backed files, free local space.

## Quick Start

**core10 (Windows):**
\\\pwsh
python onedrive_cleanup.py C:\Users\username\Documents C:\Users\username\OneDrive --report-out report.json
\\\

**core11 (worker):**
- Polls repo for cleanup tasks
- Runs \onedrive_cleanup.py --execute\
- Commits results back to \esults/\ branch

## Workflow

1. **Task file (core10):** \.github/cleanup-tasks/core10-20261207.json\
2. **Execution (core11):** GitHub Actions or manual polling
3. **Results (core11):** Push to \esults/\ with archive index + report
4. **Verification (core10):** Pull results, verify freed space

## GitHub Coordination

- **Tasks branch:** \	asks/\ - cleanup task definitions
- **Results branch:** \esults/\ - execution logs + archive indices
- **Main:** Documentation + scripts
