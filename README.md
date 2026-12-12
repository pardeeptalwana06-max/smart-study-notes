# SMART STUDY NOTES

A free, responsive, local-first study workspace. This is a static website: no account, paid API, subscription, build step, or package installation is required.

## Run locally

Open `index.html` in a modern browser. Data is stored in that browser's `localStorage` and remains on that device/browser.

## Available now

- Responsive dashboard and subject workspace
- Study paths for BTech, BCA, MCA, MTech, BA, MA, Coding/Programming, NDA, CDS, NEET, JEE, Teacher/REET, SSC, CET, Central Government Jobs, and IT Sector Jobs; each has subject/area starter suggestions, and custom subjects remain available for any field
- Add subjects, classes, and chapter-tagged topic notes
- Edit/delete notes and classes; mark topics complete and see study progress
- YouTube timestamp links for exact topic navigation
- Import timestamped `.srt`, `.vtt`, or `.txt` transcripts in the browser
- Optional live speech transcription in Hindi or English in supported browsers; the student starts/stops it and saves the transcript as a note
- Optional local screen/window/tab share during a class session, with on-demand or 30-second English/Hindi OCR that appends slide text to an automatically autosaved class note
- Sign-in page preview; authentication is not connected and passwords are never submitted or stored
- Build a recap and basic practice MCQs from saved notes locally
- Notes accept English, Hindi, Hinglish, and other Unicode text

The live speech feature relies on the browser's speech recognition provider. Audio may be sent to that provider, browser support varies, and microphone access starts only after the student presses Start. It transcribes one selected language per session; it does not translate or create AI summaries. Screen sharing stays in the browser. On-demand OCR uses the open-source Tesseract.js library and loads its code and language data from jsDelivr on first use; screen frames are processed in-browser and OCR text is only saved if the student saves the transcript. Automatic OCR is attempted every 30 seconds during an automatic class-notes session, and recognized speech/screen text is autosaved together on this device. Speech recognition support varies by browser. This is transcription and OCR, not generative AI. Screen sharing starts only after the student chooses a source in the browser picker. Use recording/sharing only where permitted. The course and exam subject lists are broad starter suggestions, not official or exhaustive syllabi. Exam patterns and state/university requirements vary. The recap and MCQ helpers are simple local note-based tools, not generative AI or fact checking. Imported files and saved notes stay in local browser storage.

## Current limits and next steps

- Generative AI explanations, AI-generated summaries/MCQs, and Hindi-English translation are not implemented. Automatic class notes combine browser speech transcription and OCR from a shared screen; both require student permission, OCR loads language data from the internet, and speech support varies by browser.
- There are no accounts or cross-device sync. Browser storage may be cleared by the user.
- YouTube links support timestamp seeking. Other video hosts may ignore the timestamp fragment.
- Mobile browsers can use the responsive website. Native Android and Windows apps have not been packaged yet.
- Import only transcripts and recordings you are permitted to use.

## GitHub Pages

Upload `index.html`, `login.html`, `styles.css`, `app.js`, and `README.md` to a repository, then enable GitHub Pages from its Settings. This static site does not require a paid host. The login page is only a UI preview; secure accounts need a backend/authentication service before sign-in can be activated.

Do not commit passwords, API keys, private student data, or copyrighted lesson files.

