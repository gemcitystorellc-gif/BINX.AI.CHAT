# BinxAI Android + API

A separate Android Studio project and Python API for the BinxAI mobile app. The mobile app provides a DeepSeek-first assistant, local chat history, a coding workspace entry point, a GitHub repository metadata checker, backend settings, and a read-only agent directory.

## Safety scope

This build intentionally does **not** load the original repository's trading agents, exchange clients, wallet signers, or order-placement modules. Live trading, paper trading, order placement, wallet signing, fund transfers, and code execution are disabled. Agent screens are catalog entries, not claims that the original agent integrations are already running.

## Android build

Requirements: Android Studio or Gradle 8.9+, JDK 17, Android SDK 35.

```bash
gradle :android:app:assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/android-app-debug.apk`.

A GitHub Actions workflow is included to build and upload the debug APK artifact on push, pull request, or manual workflow dispatch.

## Backend setup

```bash
cd backend
python -m venv .venv
# activate the environment, then:
pip install -r requirements.txt
cp .env.example .env
# Set APP_API_TOKEN and DEEPSEEK_API_KEY in .env
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Deploy behind HTTPS before connecting a phone over the internet. The Android app stores the backend URL and app token in app-private preferences. Provider keys remain on the backend.

## Current implementation status

- Android Compose application and navigation: implemented.
- Chat API with DeepSeek-first / OpenAI fallback: implemented.
- SQLite server-side conversation history: implemented.
- Android local chat history: implemented.
- GitHub repository metadata lookup: implemented; source-code review is a future integration.
- Agent directory: catalog only; original agent code is not invoked.
- Controlled code execution: intentionally disabled pending a separately reviewed sandbox service.
- APK: source and CI build workflow provided; local APK not built in this environment because Android SDK/Gradle are unavailable.

## Original source

Use the original `BinxAI/binx-dev-ai-agents` repository as reference for agent behavior. Do not import its trading/execution modules into the mobile API. Integrate individual read-only data analyzers only after reviewing their external API calls, credentials, side effects, and dependencies.

## Agent integration update

The Android Agent directory now offers Run actions that open a specialist prompt in BinxAI chat. The backend also provides authenticated `POST /api/agents/{agent_id}/run` for model-assisted, read-only agent-role analysis. The original Python agent modules are included under `original-agent-reference/` for ongoing adapter development; they are not imported or executed by this mobile backend. Live exchange execution, wallet signing, and order placement remain disabled. Configure the backend model provider key and `APP_API_TOKEN` in `backend/.env` before use.
