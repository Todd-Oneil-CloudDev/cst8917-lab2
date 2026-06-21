# Serverless Lab2
### Video Demo
https://www.youtube.com/watch?v=fVRDA_WnaNw

This guide explains how to run this Python Azure Function App on your local machine using **Azurite**, the local Azure Storage emulator.

## Prerequisites

- [Python 3.12](https://www.python.org/downloads/) (check `host.json`/`requirements.txt` for the supported version)
- [Azure Functions Core Tools v4](https://learn.microsoft.com/azure/azure-functions/functions-run-local)
- [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite) (storage emulator)
- VS Code with the **Azure Functions** and **Python** extensions (optional, but recommended)

## 1. Create a Virtual Environment & Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
.venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

## 2. Install Azurite

You can install Azurite globally via npm (requires Node.js):

```bash
npm install -g azurite
```

Or use the VS Code **Azurite extension**, which adds convenient start/stop buttons in the status bar.

## 3. Start Azurite

From a terminal, run:

```bash
azurite --silent --location ./azurite --debug ./azurite/debug.log
```

This starts three emulated services on default ports:

| Service | Port |
|---|---|
| Blob | 10000 |
| Queue | 10001 |
| Table | 10002 |

> Tip: add `./azurite` to your `.gitignore` so emulator data isn't committed.

## 4. Configure `local.settings.json`

Ensure your `local.settings.json` points to Azurite instead of a real Azure Storage account, and that the worker runtime is set to `python`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python"
  }
}
```

`UseDevelopmentStorage=true` is a shorthand that tells the Functions runtime to use Azurite's default local endpoints.

> **Note:** `local.settings.json` should never be committed to source control (it's typically in `.gitignore` already).

## 5. Run the Function App

With Azurite running in one terminal, activate your virtual environment and start the Functions host in another terminal:

```bash
source .venv/bin/activate   # if not already active
func start
```