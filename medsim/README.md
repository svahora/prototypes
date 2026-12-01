# Medic Sim: scenario training

Clickable prototype of a voice-first EMS call simulator for paramedic training and remediation.

Open `index.html` (GitHub Pages: `/medsim/`).

- Welcome screen, then a checklist of four scenarios that open in order (a coached practice run, then three calls).
- Each call is chat only: speak or type what you say and do; the scene answers; a handover ends the call.
- A countdown runs the whole call; actions cost time from one shared list ("What takes time"); questions are free.
- After the call, five "why" questions, then the call goes to a training officer for review.

Prototype only: scripted replies stand in for the AI scene, sample data, nothing is saved. Voice uses the browser's
speech recognition and speech synthesis (Chrome works best). Scene images: one photo, three drawn illustrations.
