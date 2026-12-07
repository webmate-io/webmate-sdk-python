# webmate Python SDK <img src="https://avatars.githubusercontent.com/u/13346605" alt="webmate logo" width="28"/> ![pypi](https://img.shields.io/pypi/v/webmate-sdk)

This directory contains a webmate Python SDK. 
`WebmateSession` aggregates service
clients for browser sessions, the job engine, device control, test management,
mail testing, artifacts, images, Selenium services, blob storage, and package
management.

See the [changelog](https://github.com/webmate-io/webmate-sdk-python/blob/main/CHANGES.md)
for release notes.

## Quick start

Set `WEBMATE_API_TOKEN` to your API token and `WEBMATE_PROJECT_ID` to the UUID of
a project the token can access. Set `WEBMATE_EMAIL` if your environment requires
an email address for API authentication.

```python
import os

from webmate_sdk import AuthInfo, ProjectId, WebmateEnvironment, WebmateSession

session = WebmateSession(
    auth=AuthInfo(api_token=os.environ["WEBMATE_API_TOKEN"], email=os.getenv("WEBMATE_EMAIL")),
    environment=WebmateEnvironment(),
    project_id=ProjectId(os.environ["WEBMATE_PROJECT_ID"]),
)

# Query Selenium capabilities and list jobs in the configured project.
capabilities = session.selenium.get_capabilities()
job_ids = session.job_engine.list_jobs()
```

Most client methods accept either the strongly typed identifier wrappers from
`webmate_sdk.ids` or plain strings/UUIDs.

> **Note:** Certain responses are returned as plain dictionaries instead of
> bespoke value objects. Extend or adapt the models to match your use cases.

## Requirements

- Python 3.9+
- `requests>=2.31` (installed automatically with the package)

## Install

Install the published SDK from PyPI.

```bash
python -m pip install webmate-sdk
```

## SDK tests

From a source checkout, install the SDK in editable mode with its development
dependencies and run the unit tests.

```bash
python -m pip install -e ".[dev]"
python -m pytest tests -v
```
