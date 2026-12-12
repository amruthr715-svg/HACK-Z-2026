MediBot 360 MVP
A browser-based hackathon prototype with:
Healthcare information chatbot (built-in demo responses)
Optional generative AI through OpenRouter
Text translation among English, Kannada, Hindi, Tamil, Telugu and Malayalam using MyMemory
Browser speech input (where supported) and text-to-speech
Educational health guidance cards
Login / create account (demo, stored in your browser only) with guest mode
Doctors directory preloaded with public Tumakuru hospital/clinic contacts, clickable phone links, directions, and appointment preselection; optional GPS search for additional nearby clinics
Medicine reminders: per-user schedules with in-page alerts, sound and optional browser notifications
Sakhi – Women's Health Hub: period calendar, education on periods, PCOS, anaemia, menopause and pregnancy, and a private Q&A
Hospital finder: uses GPS to list nearby hospitals on a map (OpenStreetMap)
Run it
Extract the ZIP.
Open `index.html` in Chrome or Edge.
Internet is required for online translation and optional AI responses.
Chat works in demo mode without an API key.
New features
Login: accounts live in this browser's localStorage; passwords are salted and hashed (PBKDF2). This is a demo, not real security. Use a backend (e.g. Firebase Auth, Supabase) for production.
Doctors: the Doctors tab includes a preloaded Tumakuru directory. The listed phone numbers are public hospital/clinic reception contacts, not private doctor numbers. Some entries come from public business listings; confirm the number, doctor availability and OPD schedule before visiting. GPS search can find additional nearby practices using OpenStreetMap.
Hospital finder: needs location permission and internet (Overpass API + OpenStreetMap tiles + Leaflet from cdnjs). OpenStreetMap data can be incomplete, so confirm by phone. If location doesn't work from `file://`, serve the folder instead: `python -m http.server 8000` and open `http://localhost:8000`.
Medicine reminders: add a medicine, times and days. When a dose is due you get a pop-up with Taken / Snooze 10 min / Skip, a beep, and a browser notification if you enable it. Reminders live in this browser's localStorage and only alert while the page is open. For reliable alerts you would need a backend with push notifications (or a mobile app).
Sakhi – Women's Health Hub: period calendar and predictions (estimates only), simple-language education with links to WHO and NHS pages, a pregnancy due-date calculator, and a private Q&A answered from built-in information (nothing is sent anywhere or saved). Calendar data is saved only in the browser, per user. Help line numbers are for India. Have a doctor review the education text and the Q&A answers before any public launch.
Enable generative AI (optional)
Create an API key with an AI provider supported by OpenRouter.
Open `index.html`, then press F12 to open Developer Tools.
In the Console, run:
`localStorage.setItem("medibot_api_key", "YOUR_OPENROUTER_API_KEY")`
Optional model setting:
`localStorage.setItem("medibot_model", "openai/gpt-4o-mini")`
Refresh the page.
Never publish an API key or commit it to GitHub. For a public deployment, move API calls to a secured backend and add authentication, rate limits, consent and privacy controls.
Notes
Translation uses the public MyMemory endpoint and may be limited or inaccurate. Do not translate or transmit personal medical records or treatment instructions without professional verification.
Voice input depends on browser support and microphone permission. Chrome/Edge generally provide the best support.
This is an educational demo, not a medical device. It does not diagnose, prescribe, triage, or replace professional care. For emergencies, contact local emergency services.
The demo does not save patient records.
Version 6 – GPS nearby doctor directory
The Doctors tab now requests browser location permission and searches nearby doctor practices and clinics using OpenStreetMap's Overpass API. Results are sorted by distance and show public phone numbers only when the map listing contains one, plus directions and an option to preselect the listing in the appointment request form. No fictional doctor profiles are shown. OpenStreetMap coverage can be incomplete; verify clinic identity, phone numbers, doctor availability and appointment details directly before visiting. Appointment requests remain local demo records and are not sent to clinics. GPS coordinates are used for the search in the browser and are not saved by this app.
For GPS to work, serve the site over HTTPS (or use localhost during development) and allow location access in the browser. The feature requires an internet connection.

Version 7 – Preloaded Tumakuru doctor and clinic directory
The Doctors tab now displays a ready-to-use Tumakuru directory without requiring GPS permission. It includes publicly listed consultant names where available, hospital/clinic names, specialties, addresses, clickable reception phone numbers, Google Maps directions, and a button to preselect the facility in the appointment request form. Facility numbers are not doctors' personal numbers. Public business-listing details may change; call to verify before travelling. The GPS nearby search remains available for additional listings around the patient's current location.
Version 8 – My Health Passport / PDF health reports
The Doctors and Appointments features remain available. A new Health Reports section lets a patient create a printable health summary with patient details, optional vital-sign entries, symptoms, medical history/allergies, medicines/supplements and questions for a clinician.
Generates a downloadable PDF using jsPDF (loaded from a CDN, so an internet connection is required for PDF generation).
Shows a preview before download and keeps up to 20 report summaries in this browser's local storage.
Provides re-download and delete controls for saved reports.
Report data is stored locally in the current browser/device; it is not uploaded to a clinic or cloud service.
This is a patient-entered summary, not an AI diagnosis, clinical interpretation or medical record system. A qualified clinician should review the information.
