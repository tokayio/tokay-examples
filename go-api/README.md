# Go API

A Go API built with `net/http` lists and adds todos and answers health checks. Tokay compiles the source and runs the binary as one Web Service.

The code is the standard library server you would write for any Go host, with no framework and no Dockerfile. Tokay compiles it for you, so there is no binary to build or upload.

## Guide and download

Read the full guide at https://tokay.io/examples/go-api. You can also download the
complete project at https://tokay.io/examples/downloads/go-api.zip.

## What it does

The root route tells you which Go runtime compiled the service.

Fetch `/todos` to see three starting tasks. Post a JSON title and the API adds it with the next ID. Malformed JSON, unknown fields, and blank titles receive a `400` response.

Use `/health` when you need a simple check that the process is answering requests.

## Deploy with your AI assistant

[Connect your assistant to Tokay](https://tokay.io/getting-started/use-your-ai-assistant) once if you haven't yet. Then give it this folder or the example's GitHub URL, and ask it to deploy the API and confirm that `/health` returns `{"ok":true}`.

Working from a script instead? Use the [Tokay API](https://tokay.io/docs/api) with [our agent instructions](https://app.tokay.io/llms.txt). Never put a Tokay token in this folder or in the deployed app.

## Paste or upload

1. Open Tokay and choose **Add code**, then **Paste or upload**.
2. Upload `main.go` and `go.mod`, then choose **Analyze**.
3. Tokay detects one Web Service. Choose a Project, then choose **Go live**.
4. Continue the deployment and choose **Go live** if prompted.
5. When the Service status says **Live**, copy the live URL from the top section.

## Push with Git

1. Open Tokay and choose **Add code**, then **Git**.
2. Create a repository and follow the Git setup commands shown by Tokay.
3. Push this folder, then choose **Configure service**. Choose a Project, then choose **Go live**.
4. Continue the deployment and choose **Go live** if prompted.
5. When the Service status says **Live**, copy the live URL from the top section.

## Try it

Point the commands at your live URL and prove that a write appears in the next read.

```sh
export APP_URL="https://your-app.tokay.app"
curl -X POST "$APP_URL/todos" \
  -H 'Content-Type: application/json' \
  -d '{"title":"ship the next thing"}'
curl "$APP_URL/todos"
```

The list includes the new title while this process is running. A new deploy resets the list to the samples, because the Go process holds todos in memory.

## How it works

Tokay detects the Go module from `go.mod`, builds `main.go`, supplies `PORT`, and starts the program.

## Secrets

There are no secrets to configure. The API has no outside dependencies.

## Grow from here

Browse the [Tokay examples catalog](..) when you want saved data or background work.
