# HyperTest v2: Generate Reports from CLI

This guide explains how to generate HyperTest reports for your PoC setup using Docker Compose.

---

## Step 1: Check running containers

Run the following command to see all running containers:

```bash
docker ps
```

**Example output:**

```
CONTAINER ID   IMAGE                          ...   NAMES
a1b2c3d4e5f6   public.ecr.aws/hypertestco/...  ...   hypertest_backend_1
```

Look for the **backend container**, e.g., `hypertest_backend_1`.

---

## Step 2: Generate report via CLI

Run the report generation command using Docker Compose:

```bash
docker compose exec backend \
  node dist/app/initializer.js exec generate-report \
  --from "2025-10-16T00:00:00Z" \
  --to "2025-10-16T12:00:00Z" \
  --output /tmp/ht-report.json \
  --type detailed
```

**Parameters explained:**

* `--from` → Start timestamp (ISO 8601)
* `--to` → End timestamp (ISO 8601)
* `--output` → Path **inside the container** to save the report
* `--type` → `summary` (high-level) or `detailed` (full trace/log data)

---

## Step 3: Copy report to host

Copy the report from the container to your host machine:

```bash
docker cp $(docker ps -qf "name=hypertest_backend_1"):/tmp/ht-report.json ./ht-report.json
```

Now the report file is available in your current directory on the host.

---

## Step 4: View the report

For **JSON reports**:

```bash
cat ht-report.json | jq
```

For **CSV or HTML reports**, open the file in Excel or a browser.

---

## Optional: Generate report for a specific session

If you want a report for a particular test session:

```bash
docker compose exec backend \
  node dist/app/initializer.js exec generate-report \
  --session <SESSION_ID> \
  --output /tmp/ht-report.json \
  --type detailed
```

Replace `<SESSION_ID>` with the session ID you want to report on.

---

## Notes

* Ensure the **HyperTest backend container is running** before generating reports.
* Make sure the **time range matches your test traffic**.
* You can automate report generation by wrapping these commands in a shell script.
