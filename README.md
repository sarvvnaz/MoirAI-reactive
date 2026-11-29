# MoirAI Reactive

I built MoirAI during my research internship at TELAB, University of Tehran. I wanted to understand what might help someone come back to studying English after getting distracted. My starting point was a familiar problem: you can know exactly why you want to improve your English and still find it hard to return to the page.

I used episodic future thinking (EFT) to make that goal more concrete. I asked learners to imagine one moment when their English would matter, then turned that scene into an illustrated reminder they could see when they drifted away from the reading.

## How I designed the study flow

1. **Set up the study.** After consent and baseline questions, the backend assigns each participant to one group at signup. The EFT group builds a personal scene. The control group skips that conversation and receives generic reminders. Both groups use the same reminder triggers.
2. **Build a scene one detail at a time.** The chatbot asks about the learner’s goal, time, place, activity, surroundings, people and feelings. The learner can type an answer or edit a suggestion when they’re stuck.

   <img src="docs/images/chat-suggestions-p16.png" alt="The chatbot offers editable suggestions while the learner describes a future scene" width="520">

   *The guided conversation and editable suggestions. Project report, p. 16.*

   **English translation** — The learner says, “On a weekend afternoon in spring.” The chatbot asks, “Where exactly are you that day?” The suggestion sheet says, “Pick one and change it however you like.” The choices are a place to study, a busy public place, or somewhere quiet you like.

3. **Turn the scene into a reminder.** The chatbot writes a short first-person scene from the answers. The learner can edit or confirm it. The backend uses that confirmed scene to prepare a short cue and an image for the reading session.

   <img src="docs/images/scene-review-p16.png" alt="The learner reviews the first-person future scene" width="520">

   *The scene is reviewed before the reminder is created. Project report, p. 16.*

   **English translation** — “I’m writing the results section of my paper in English. The words come easily as I type. I’m with my colleagues and professors, and I feel calm and at ease. It’s a weekend afternoon in spring, and I’m on the third floor at the University of Toronto.” The scene also describes a cup of tea, a silver laptop, and snow stuck to the window.

4. **Start reading.** Participants read an assigned English passage and answer questions. The study flow includes two sessions and post-session feedback.

   <img src="docs/images/research-reader-p14.png" alt="The study reader shows the assigned English passage" width="520">

   *The reading task used in the prototype. Project report, p. 14.*

   **English translation** — “Study session. Read the passage, then answer the questions below. There’s no rush.”

5. **Show the reminder when the learner steps away.** If the reader is inactive while the app is open, Flutter can show the cue in the reading page. If they switch tabs or windows, the Chrome extension can show it on another eligible page, with an eight-second cooldown. The learner can dismiss it or return to the reading.

   <img src="docs/images/reminder-overlay-p19.png" alt="The browser extension shows a personalized image and a return-to-reading button" width="520">

   *An off-tab reminder with a button to return to the text. Project report, p. 19.*

   **English translation** — “Calm and excited in the university courtyard, you’re talking with your friends about your future.” The button says “Return to reading.”

## Challenges that changed the design

**The questionnaire made it hard to get started.** In a three-person review of the first version, some people found the form difficult or stressful. I replaced it with a conversation that asks for one detail at a time. Editable suggestions give the learner somewhere to start, and reviewing the final scene gives them a chance to correct it before the app makes the reminder.

**The reading page couldn’t reach someone on another tab.** I added a Chrome extension for that case and kept the in-app overlay for inactivity. I treated both signals as imperfect. Someone might pause to think or switch tabs to look up a word. The cooldown limits repeated off-tab prompts. The checked-in app uses a 10-second idle threshold for development, while the report specifies 90 seconds for the study protocol.

**Return behavior needed to be observable.** I kept each participant’s assignment fixed and used the same triggers in both groups. The app records a research event for each tab switch or inactivity trigger, then tracks whether the learner returned, how long it took, and how long they read afterward. It also logs repeated disengagement, dismissal and use of the return button. The design compares the whole guided EFT experience, including its personalized cue, with a generic reminder. It can’t isolate the contribution of the chatbot or the image on its own.

## What I learned from testing

The early review showed where people got stuck with the questionnaire. A later five-person pilot of the redesigned experience gave generally positive feedback. The full two-group comparison remains future work, so I don’t yet know whether personalized reminders improve return behavior, future-self continuity or study intention. The planned evaluation includes event logs and self-report measures. The Persian translations and study-authored items still need to be documented before formal data collection.

I later adapted the guided conversation into [MoirAI Product](https://github.com/sarvvnaz/MoirAI-product), where readers can bring their own PDFs and goals.

## Components

- `Frontend/` — Flutter application and participant flow.
- `Backend/` — FastAPI API, study data, reminder generation, compiled Flutter
  web build, and the downloadable Chrome extension.
- `Backend/app/static/moirai-extension.zip` — extension installer downloaded
  from the in-app setup screen.
- `Backend/app/static/moirai-extension/` — readable extension source.
- `RUN_PROJECT.md` — expanded local setup and troubleshooting instructions.

FastAPI serves the Flutter build, API, reminder images, and extension from one
origin. This is intentional: Flutter resolves API URLs against the page origin,
and Chrome only accepts external extension messages from origins listed in the
extension manifest.

## Requirements

- macOS, Linux, or Windows with a Unix-compatible shell for the helper scripts
- Python 3.12 or 3.13
- Chrome or another Chromium browser supporting Manifest V3
- Flutter SDK only when rebuilding the frontend

Python 3.14 is not recommended for the pinned dependencies. It may lack a
compatible `pydantic-core` wheel and attempt to install Rust during `pip
install`.

## How to run

### 1. Configure the backend

```bash
cd Backend
cp .env.example app/.env
```

Edit `app/.env`. For a local SQLite run, start with:

```dotenv
DEBUG_MODE=True
DATA_DIR=./data
DATA_PERSISTENT=false
DATABASE_URL=sqlite:///./data/app.db
```

Generate the signing secrets and place them in `app/.env`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(48))"
python3 -c "import secrets; print(secrets.token_urlsafe(48))"
```

Use one result for `SECRET_KEY` and the other for `ADMIN_EXPORT_KEY`. Add the
appropriate model-provider key described in `.env.example`.

### 2. Create the environment and start the application

On macOS:

```bash
brew install python@3.12
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000>. The backend already contains a compiled Flutter
web build, so Flutter is not required for this first run.

### 3. Install and connect the extension

The participant flow includes an extension setup page. It downloads
`/static/moirai-extension.zip` from the same backend that served the app.

1. Click **Download extension** in the app.
2. Extract the ZIP.
3. Open `chrome://extensions`.
4. Enable **Developer mode**.
5. Select **Load unpacked** and choose the extracted `moirai-extension` folder.
6. Return to the app.

The page checks for the extension every four seconds and sends the logged-in
participant token when it becomes available. Chrome does not permit a normal
website to silently install an unpacked extension, so the **Load unpacked** step
cannot be automated.

The manifest key and Flutter client both resolve to this stable extension ID:

```text
kpkfnoihiigfebpojgabfkbippafdhah
```

### 4. Verify the integration

After signing in and reaching a study session:

1. Confirm the setup page reports that the extension is connected.
2. Switch to another tab and verify that the extension reminder appears.
3. Return to the study, remain inactive for the configured threshold, and
   verify that the in-app reminder appears.
4. Inspect the backend data export or database for corresponding
   `tab_switch`, `idle`, `reminder_shown`, and return data.

## Relevant backend contract

The extension uses these existing endpoints:

- `GET /api/extension/reminder-set` — fetch the participant's assigned assets.
- `GET /api/extension/status` — recover active-session state after a service
  worker restart.
- `POST /api/extension/session` — set active/inactive study-session state.
- `POST /api/research/event/reminder-shown` — record what was displayed.
- `POST /api/research/event/return` — record return to the study.

There are no scheduled cue or disengagement endpoints in this version.

## Rebuilding the frontend

Flutter should still be served through FastAPI for local integration testing.
Running it on a separate port without a proxy makes it call the wrong origin.

```bash
cd Backend
PUB_OFFLINE=0 ./scripts/build_web.sh
```

The script builds `Frontend/` and replaces `Backend/app/web/`.

## Deployment package

Build a clean backend upload after rebuilding Flutter:

```bash
cd Backend
./scripts/package_deploy.sh
```

For an unchanged frontend build:

```bash
SKIP_WEB=1 ./scripts/package_deploy.sh
```

The deploy archive is written to `Backend/dist/moirai-deploy.zip`. Runtime data
must be mounted at the path configured by `DATA_DIR`; otherwise redeployment
will erase the SQLite database and generated reminders.

## Security and repository hygiene

- Never commit `.env`, database files, generated participant reminders, or a
  private extension key.
- Configure production secrets in the hosting platform.
- The public manifest key is intentionally committed because it keeps the
  extension ID stable; it is not the private signing key.
- The root `.gitignore` excludes local environments and large generated build
  directories that previously caused oversized Git pushes.

## Research status and limitations

This repository is an experimental research implementation, not a validated
clinical or educational product. Before formal data collection:

- replace the 10-second development idle threshold with the protocol value;
- complete and verify the full citation for the Asayama manipulation check;
- verify the Persian forward/back translations and document that no validated
  Persian version is claimed;
- test persistence across a real deployment so participant data and reminder
  images survive redeployment;
- freeze the protocol and software version used for the final sample.

## Troubleshooting

### `No space left on device` while installing Rust

Free disk space, remove the failed virtual environment, and recreate it with
Python 3.12. A normal installation should use the published `pydantic-core`
wheel and should not need a Rust toolchain.

### `No module named uvicorn`

The earlier dependency installation failed before Uvicorn was installed.
Activate the Python 3.12 environment and rerun:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

### Extension does not connect

- Confirm the app is opened at `http://127.0.0.1:8000`, `http://localhost`, or
  one of the HTTPS origins listed in the extension manifest.
- Confirm the extension ID matches the value above.
- Reload the extension and return to the setup screen.
- Check the extension service-worker console in `chrome://extensions`.
