# Getting started with the free local demo

This personal project runs on your computer with Docker Compose. The default `APP_MODE=demo` requires no AWS account, Bedrock access, or paid model. It does not change real infrastructure.

## Start

1. Start Docker Desktop and wait for its engine to be ready. Ports 5173 and 8000 must be free.
2. In the repository directory, copy `.env.example` to `.env` (`Copy-Item .env.example .env` in PowerShell, or `cp .env.example .env` in Bash).
3. Run `docker compose up --build -d` and wait for `docker compose ps` to show `db` and `backend` as healthy and `frontend` as running.
4. Create your local administrator in a separate terminal:

   ```powershell
   docker compose exec backend python -m app.core.users_cli create-user --email you@example.com --role admin
   ```

   Replace the example email with your own. Enter a password of at least 12 characters when prompted. No account or password is supplied by the repository.
5. Open [http://localhost:5173](http://localhost:5173) and sign in.

## Verify the workflow

1. Open the seeded **Checkout API returns HTTP 500 after deployment** incident. It contains explicit synthetic logs and an error rate.
2. Select **Run investigation**. The trace should show triage, investigation, knowledge, supervisor, remediation, and security steps. The incident should become **awaiting approval**.
3. Read the evidence and proposal. Select **Approve** or **Reject**. This records a review and generates a report; it does not run a migration or deployment.
4. Check the final report for the decision and its **Simulated validation** label. To try the other decision, create another incident with the same sample log lines, then analyze it.
5. Create a new incident without log lines and analyze it. It should **escalate** because the app cannot support a root-cause proposal without evidence.

The sample PowerShell API flow in the [README](../README.md#sample-api-requests) demonstrates authenticated API calls if you prefer the command line. The [evaluation notes](evaluation.md) explain the synthetic benchmark and its limits.

## Stop or troubleshoot

`docker compose down` stops the containers while keeping the local database. `docker compose down -v` also removes the database volume and its users, incidents, and reports. If startup or sign-in fails, see [troubleshooting](troubleshooting.md). If the seeded incident was already completed, create a fresh incident with the sample log lines to repeat the approval flow.
