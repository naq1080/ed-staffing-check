# ED Staffing Check

A single-file prototype built for MGS 430 (AI Management Consulting), "Vibe Coding a Thing" assignment.

An emergency department charge nurse enters the nurses on duty, patients at three acuity levels (ESI 1–2, ESI 3, ESI 4–5) and the average wait time. The tool returns a green / yellow / red staffing status, the weighted workload per nurse, how many more nurses would bring the workload to green, the reasons behind the rating, and a running shift log.

## Run it

Download `tool.html` and double-click it. No server, install or login.

## Note

The weights (critical = 2, urgent = 1, non-urgent = 0.5) and thresholds (green: load ≤ 4 and wait < 30 min; yellow: load ≤ 5 and wait ≤ 60 min) are example values for a class prototype, not a clinical staffing standard. Do not enter patient names or other identifying information.
