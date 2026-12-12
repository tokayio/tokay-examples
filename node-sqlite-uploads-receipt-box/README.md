# Receipt box with SQLite and file uploads

A Node.js receipt box stores receipt images and their SQLite records and totals each month. Tokay runs it as one Web Service on persistent storage.

The database and the uploads sit side by side in one directory, the way a small app usually starts. Tokay keeps that directory through restarts and deploys, so the images need no separate object storage service.

## Guide and download

Read the full guide at
https://tokay.io/examples/node-sqlite-uploads-receipt-box. You can also download the
complete project at
https://tokay.io/examples/downloads/node-sqlite-uploads-receipt-box.zip.

## What it does

The page begins with two sample receipts and shows their combined amount for the current month.

Use **Add a receipt** to save a merchant, amount, category, date, and JPEG, PNG, or WebP image. The new card links to the full upload.

Choose another month and press **Show month** to see only that period's receipts and total.

## Deploy with your AI assistant

[Connect your assistant to Tokay](https://tokay.io/getting-started/use-your-ai-assistant) once if you haven't yet. Then give it this folder or the example's GitHub URL, and ask it to deploy the receipt box, add one receipt with an image, and confirm that both survive another deployment.

Working from a script instead? Use the [Tokay API](https://tokay.io/docs/api) with [our agent instructions](https://app.tokay.io/llms.txt). Never put a Tokay token in this folder or in the deployed app.

## Paste or upload

1. Open Tokay and choose **Add code**, then **Paste or upload**.
2. Upload this whole folder and choose **Analyze**.
3. Tokay detects one Web Service. Choose a Project, then choose **Go live**.
4. Continue the deployment and choose **Go live** if prompted.
5. When the Service status says **Live**, click the live URL in the top section to open the receipt box.

## Push with Git

1. Open Tokay and choose **Add code**, then **Git**.
2. Create a repository and follow the Git setup commands shown by Tokay.
3. Push this folder, then choose **Configure service**. Choose a Project, then choose **Go live**.
4. Continue the deployment and choose **Go live** if prompted.
5. When the Service status says **Live**, click the live URL in the top section to open the receipt box.

## Try it

1. Add a receipt with your own image and open its thumbnail at full size.
2. Note the monthly total, then deploy the same code again.
3. Return to that month. The record, total, and uploaded image are all still there.

The two sample receipt illustrations are original assets dedicated to CC0 1.0 Universal.

## How it works

The server keeps the SQLite database and an `uploads` folder of images inside `TOKAY_DATA_DIR`, the persistent directory Tokay supplies. Each receipt card shows the record beside its image, so you can check both at a glance.

The server checks file type and enforces a 3 MB limit before saving an upload. Each receipt and its image are stored with triple redundancy across separate machines, including offsite copies. Read [Files and persistent storage](https://tokay.io/docs/persistent-storage) for details.

## Secrets

There are no secrets to add. SQLite and the uploaded images use Tokay's persistent storage.

## Grow from here

Try the [Prisma migrations walkthrough](../node-prisma-migrations-walkthrough) when you want PostgreSQL and reviewed schema changes.
