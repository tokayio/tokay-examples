# Python FastAPI PostgreSQL AI research queue

A Python AI research queue built with FastAPI and PostgreSQL turns a question into evidence notes and a brief. Tokay runs a Web Service and Background Worker.

Each job saves a checkpoint in PostgreSQL after every step, so an interrupted job resumes where it stopped. You can prove the queue and recovery path without paying for a model. Three bundled documents drive the default demo, and an optional Anthropic key upgrades the same workflow to model generated notes and synthesis.

## Guide and download

Read the full guide at
https://tokay.io/examples/python-fastapi-postgres-ai-research-queue. You can also
download the complete project at
https://tokay.io/examples/downloads/python-fastapi-postgres-ai-research-queue.zip.

## What it does

The page starts with a completed heat pump brief so you can see what a finished result looks like.

Enter a research question and press **Start research**. The job moves through reading documents, building evidence notes, drafting the synthesis, and saving the result while the page updates live.

Check **Restart the worker once during this job** to watch recovery happen on purpose. The replacement process continues after the saved second step instead of repeating the job from the beginning.

## Deploy with your AI assistant

[Connect your assistant to Tokay](https://tokay.io/getting-started/use-your-ai-assistant) once if you haven't yet. Then give it this folder or the example's GitHub URL, and ask it to deploy exactly one Web Service and one Background Worker, connect both to the same `app` PostgreSQL database, and verify that only the Web Service owns the Alembic migration.

For real model synthesis, ask your assistant to set `ANTHROPIC_API_KEY` as a shared Project Secret too. Your assistant asks you for the key. Never put the key in this folder.

Working from a script instead? Use the [Tokay API](https://tokay.io/docs/api) with [our agent instructions](https://app.tokay.io/llms.txt). Never put a Tokay token in this folder or in the deployed app.

## Paste or upload

1. Open Tokay and choose **Add code**, then **Paste or upload**.
2. Upload this whole folder and choose **Analyze**. Tokay detects exactly one Web Service in `web` and one Background Worker in `worker`.
3. Both Services start included. Choose one Project, then choose **Go live with 2 services**.
4. Open each Service's **Environment** page. Under **From your databases**, find `DATABASE_URL`, choose **Confirm database**, keep `app`, then choose **Confirm**. Do this for both Services so the page and worker use the same jobs and checkpoints.
5. Check that only the Web Service shows the Alembic migration, so the database change never runs twice.
6. Continue the deployment and choose **Go live** if prompted. When the Web Service is live, open the research queue from its URL.

## Push with Git

1. Choose **Add code**, then **Git**.
2. Create a repository, follow the Git setup commands shown by Tokay, and push this whole folder. Then choose **Configure service**.
3. Both Services start included. Choose one Project, then choose **Go live with 2 services**.
4. Confirm the `app` database on both Services and check that only the Web Service shows the Alembic migration.
5. Continue the deployment and choose **Go live** if prompted. Open the research queue from the Web Service's live URL.

## Try it

1. Submit the provided heat pump question and wait for its four steps to finish.
2. Run it again with **Restart the worker once during this job** checked. Confirm that a later attempt resumes after step two.
3. Deploy both Services again. The completed briefs and recovery evidence are still in PostgreSQL.

## Add real model synthesis

Open the Background Worker's **Environment** page and find `ANTHROPIC_API_KEY` under **From your code**. Choose **Set value**, paste your key, and save. Tokay redeploys the Background Worker with the key.

New jobs now call Anthropic once for each bundled document and once for the final synthesis. The result badge changes to **Anthropic**. The page keeps showing saved progress while those model calls run.

## How it works

You avoid competing schema changes because the Web Service owns the Alembic migration for both processes. The Background Worker uses those tables without running the migration again.

Each claimed job has a short lease that the worker renews while saving progress. If the process disappears, the lease expires and another worker continues from the checkpoint. `FOR UPDATE SKIP LOCKED` prevents two live workers from claiming the same job.

The queue retries a temporary failure up to three times. SSE updates the page without a refresh, while PostgreSQL is the source of truth if that browser connection closes.

## Secrets

| Name | Required | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | No | Turns the bundled document demo into model synthesis with several calls. Keep the key in encrypted Project storage. |

## Grow from here

Try the [PostgreSQL task tracker](../node-express-postgres-task-tracker) when you want a smaller starting point for migrations and saved CRUD data.
