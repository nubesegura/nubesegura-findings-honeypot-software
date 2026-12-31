# nubesegura-findings-honeypot-software

Test repository. It has old Python packages with known vulnerabilities **on purpose**, to see real findings in the findings tracker.

- `requirements.txt` is only scanned. Nothing installs it, nothing is built and nothing is deployed. Do not copy it.
- `.github/workflows/findings-report.yml` sends the result of `main` to the tracker, on each push and on Mondays.
- `.github/workflows/findings-check.yml` compares the findings with the exceptions of the tracker; it is run by hand, and a red run is expected until they are accepted.
- To see a finding solved, put a fixed version of the package, with its hashes, and merge to `main`.
