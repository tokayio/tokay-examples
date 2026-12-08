# Node Express SQLite guestbook

A guestbook lets visitors sign with their name and a note, then keeps every entry through refreshes, restarts, and new deployments. Tokay runs it as one Web Service and keeps its SQLite file safe between deployments.

Deploying to Tokay for the first time? Start here. There are no secrets to set and no database to create, so the guestbook is online in a few minutes. Then it shows you something many hosts get wrong. On those hosts each deploy starts from a fresh disk and a SQLite file goes with it. Here your notes are still there after a redeploy.

## Guide and download

Read the full guide at https://tokay.io/examples/node-express-sqlite-guestbook. You can also download the
complete project at https://tokay.io/examples/downloads/node-express-sqlite-guestbook.zip.

## What it does

The page opens with a welcome note from Tokay and a form for your name and note.

Press **Sign the book** and your message appears at the top with its author and time. The entry count updates with it.

The last line of the page says when this version started and how many saved notes it found. After a new deployment, that line is where you watch your data come through.

Leave either field blank and the page asks you to fill in both without losing what you already typed.

## Deploy with your AI assistant

[Connect your assistant to Tokay](https://tokay.io/getting-started/use-your-ai-assistant) once if you haven't yet. Then give it this folder or the example's GitHub URL, and ask it to deploy the guestbook and confirm the page opens.

Working from a script instead? Use the [Tokay API](https://tokay.io/docs/api) with [our agent instructions](https://app.tokay.io/llms.txt). Never put a Tokay token in this folder or in the deployed app.

## Paste or upload

1. Open Tokay and choose **Add code**, then **Paste or upload**.
2. Upload `server.js` and `package.json`, then choose **Analyze**.
3. Tokay detects one Web Service. Choose a Project, then choose **Go live**.
4. Continue the deployment and choose **Go live** if prompted.
5. When the Service status says **Live**, click the live URL in the top section to visit your guestbook.

## Push with Git

1. Open Tokay and choose **Add code**, then **Git**.
2. Enter a repository name and choose **Create repository**.
3. Follow the Git setup commands shown by Tokay, then push this folder.
4. After Tokay analyzes the files, choose **Configure service**. Choose a Project, then choose **Go live**.
5. Continue the deployment and choose **Go live** if prompted.
6. When the Service status says **Live**, click the live URL in the top section to visit your guestbook.

## Try it

1. Sign the book with your name and a note.
2. Choose **Redeploy** on the Service page, or ask your assistant to redeploy it.
3. Open the live URL. The start time on the last line is new, and your note is still at the top.

## How it works

The page, the form, and the storage live in one small `server.js` file, and nothing in this folder is written for Tokay. There is no Dockerfile and no config file. Tokay reads `package.json`, recognizes an Express app, builds it, and gives it an HTTPS address.

The server stores notes in a SQLite file under the persistent data directory Tokay supplies. The same file is available after the app restarts or you deploy new code.

Tokay also replicates persistent data beyond the app and takes periodic offsite snapshots. Read [Files and persistent storage](https://tokay.io/docs/persistent-storage) when you want the storage details.

## Secrets

This guestbook has no secret to configure. Tokay gives the app a persistent directory for its SQLite file.

## Grow from here

Try the [PostgreSQL task tracker](../node-express-postgres-task-tracker) when you want a larger app with tasks, filters, and an API. When your own app is ready, [Getting started](https://tokay.io/getting-started) shows every way to bring it to Tokay.
