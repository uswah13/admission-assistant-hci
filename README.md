# admission-assistant-hci
# Admission Assistant

**A conversational form filler that replaces long web forms.**

Admission Assistant is a mobile-first web app that fills a university admission form through a chat. It asks one question at a time, explains each field, checks every answer straight away, and lets the user review and edit before submitting. It works in English and Urdu (right-to-left layout) and accepts typed or spoken answers.

## Academic project information

| | |
|---|---|
| Project | Project 22: Conversational form filler that replaces long web forms |
| Application | Admission Assistant |
| Student | Uswah Zulfiqar |
| Registration no. | BSEF23M548 |
| Institution | PUCIT |
| Course | Human-Computer Interaction |
| Instructor | Maam Mudassira |
| Type | Individual |

## Problem statement

Applicants who fill long online forms (admission, job, government) often feel overwhelmed by the number of fields and unclear questions, find typing on a phone hard, and worry about their data. Admission Assistant explores whether a step-by-step conversation, with hints, instant checks, quick-reply buttons, voice input and Urdu support, makes a long form easier to finish.

An exploratory survey (10 responses, ages 18 to 30) informed the priorities: 8 of 10 had given up on a form halfway, 7 of 10 reported too many fields, 6 of 10 found typing on a phone hard, 5 of 10 wanted an explanation of each question, 4 of 10 wanted an easy way to correct answers, and 7 of 10 prefer to use both Urdu and English. The sample is small and similar, so these are indicators, not proof. Details are in `docs/D01_User_Research.docx`.

## Features

- **One question at a time** with a short hint under each question, a progress bar and "Question X of 8".
- **Instant validation** with specific messages for name, father's name, CNIC (13 digits, auto-formatted), date of birth (real date, age 15 to 35), mobile number (11 digits starting with 03), email, program and matric percentage. Urdu digits are accepted.
- **Back** removes the previous answer and re-asks it.
- **Review screen** with an Edit button on every answer, then a confirmation with a reference number.
- **English and Urdu** with right-to-left layout. Switching language keeps the answers and the current question.
- **Use normal form** shows all eight fields on one page with the same answers, and **Back to chat** returns to the first unanswered question.
- **Quick-reply buttons** for the program question (BSSE, BSCS, BBA, BSEE).
- **Voice input** through the browser's Web Speech API (English and Urdu where the browser supports it), with a typing fallback.
- **Accessibility features:** large touch targets, visible keyboard focus, labelled icon buttons, a live region for new messages, high-contrast colours, dark mode and reduced-motion support.

## Technology stack

HTML · CSS · vanilla JavaScript (one file, no build step) · Web Speech API · Google Fonts (Atkinson Hyperlegible, Noto Naskh Arabic).

Design screens were generated in Google Stitch and linked into a clickable prototype in Figma. A separate build of the same design was generated with Lovable (see Links). That build's source is kept inside Lovable and is not in this repository.

## How to run

No installation is needed.

1. Download or clone this repository.
2. Open `index.html` in Chrome or Edge.

Optional: to host it, open **Settings > Pages**, choose the `main` branch and save. GitHub then gives you a live link. Serve over HTTPS if you want to use the microphone, because speech recognition needs a secure context (opening the file locally or from localhost is fine for testing).

## Data and privacy

- All answers are kept in the browser's memory on your own device. The app does not send them to a server.
- If you use voice input, your browser may send the audio to its own speech service, depending on the browser.
- Use made-up information when testing. Do not enter a real CNIC or phone number in a prototype.

## Known limitations

- **Voice input is unreliable.** It depends on the browser and microphone permission, and Urdu recognition is weaker than English. Typing always works.
- **The privacy message** described in the requirements is not yet shown in this prototype.
- **Small, similar survey sample:** 10 respondents aged 18 to 30, comfortable with technology. Older, low-literacy and screen-reader users are not represented.
- **The evaluation data is simulated.** The results in `docs/D08_Usability_Test_Plan_and_Results.docx` and the evaluation workbook are fictional records created for demonstration, as permitted by the course instructor. No participants used the app.
- **Persona details** beyond the survey are illustrative, and two persona variations are assumptions.
- **One fixed eight-field form**, not a configurable one. No backend and no real submission to a university system.
- **Accessibility is designed for, but not formally verified** with a screen reader or contrast checker.
- Two implementations of the design exist (this hand-coded prototype and the Lovable build) and were produced separately.

## Documentation

All project documents are in the `docs` folder (Word format).

| Document | Contents |
|---|---|
| D01 User Research | Survey method, results, open answers, limitations, raw data |
| D02 Personas and Empathy Maps | Two personas with six variations and evidence labels |
| D03 Journey Maps | As-is and to-be journey maps |
| D04 Hierarchical Task Analysis | As-is and to-be task models |
| D05 Software Requirements Specification | User stories, functional and non-functional requirements, validation rules |
| D06 User Flows and State Transition Networks | Flow, STN, transitions and test cases |
| D07 System Architecture and Development Plan | Architecture, tools, risks |
| D08 Usability Test Plan and Results | Test plan, materials, simulated results |
| D09 UI Design and Design Rationale | Stitch screens, heuristics, accessibility checklist |
| D10 User Manual | How to use the app |
| D11 AI Usage and Prompts | Tools used, prompts, what was real and simulated |
| D12 Final Report and Presentation Draft | Summary, presentation outline, demo script, checklist |
| 07_Traceability_and_Evaluation.xlsx | Traceability matrix and evaluation workbook (simulated data) |

## Links

- Lovable build of the same design: https://admissionassistant.lovable.app
- Figma prototype: https://www.figma.com/design/wo2IwtWZ2GYTuQ2CLQVCLz/Untitled?node-id=1-198&t=EQTnjj8zFsY9KPPA-1
- Jira board: https://uswahzulfiqar.atlassian.net/jira/software/projects/SCRUM/boards/1

## Future enhancements

- Verify the accessibility checklist with a screen reader and a contrast checker.
- Support multiple forms from a configuration file.
- Add a secure backend with consent and encryption.
- Improve Urdu speech support and add text-to-speech.

## AI usage

Built with AI assistance (Claude, Google Stitch, Lovable) and reviewed by the author. The prompts and what each tool did are listed in `docs/D11_AI_Usage_and_Prompts.docx`.
