# CareSync (LongCare) — 90-Second Intro & Walkthrough Script

A ready-to-read script for a short demo/pitch video (~90 seconds), plus a scene-by-scene
walkthrough guide showing what to click/show on screen.

---

## 🎙️ 90-Second Script

> **[0:00–0:10] Hook / Problem**
> "Hospitals still juggle paper records, scattered spreadsheets, and phone-tag scheduling.
> **CareSync** — also known as LongCare — is a full-stack hospital management system that
> brings patients, doctors, and admins onto one modern platform."

> **[0:10–0:25] What it is**
> "Built with **Next.js** on the frontend and **FastAPI** on the backend, CareSync handles
> everything from login and registration to appointment scheduling and patient records —
> with **LangGraph-powered AI** built in for smart suggestions and workflow automation."

> **[0:25–0:45] Core features (show dashboard)**
> "Admins get a full dashboard: manage employees, patients, and appointments, view analytics
> with interactive charts, and track hospital activity in real time. Patients get their own
> portal to book appointments, view medical history, and track their health over time."

> **[0:45–1:05] AI Agent (show chat/agent UI)**
> "The standout feature is the built-in AI health assistant, powered by LangGraph — it can
> answer patient questions, pull in relevant health data, and guide users through the app,
> making healthcare feel a little more human."

> **[1:05–1:20] Tech under the hood**
> "Under the hood: secure authentication with NextAuth and JWT, PostgreSQL for data storage,
> Cloudinary for media, and a REST API layer connecting the Next.js frontend to the FastAPI
> backend seamlessly."

> **[1:20–1:30] Close / CTA**
> "CareSync — one platform to connect patients, doctors, and admins, with AI built in from
> day one. Check out the repo to get started."

---

## 🎬 Scene-by-Scene Walkthrough (what to show while narrating)

| Time | Screen / Action | Files / Routes involved |
|------|------------------|--------------------------|
| 0:00–0:10 | Landing page (`/`) — hero section, homepage | [app/page.tsx](../app/page.tsx), [ui/home/HomePage.tsx](../ui/home/HomePage.tsx) |
| 0:10–0:25 | Login / Register flow | [app/login/page.tsx](../app/login/page.tsx), [ui/loginpage/LoginPage.tsx](../ui/loginpage/LoginPage.tsx), [app/api/auth](../app/api/auth) |
| 0:25–0:35 | Admin dashboard — cards, charts, top doctors, recent patients | [app/dashboard/admin/page.tsx](../app/dashboard/admin/page.tsx), [ui/AdminDashboardFront](../ui/AdminDashboardFront) |
| 0:35–0:45 | Patient management (add/find/show employee & patients) | [ui/dashboard/AddEmployee.tsx](../ui/dashboard/AddEmployee.tsx), [ui/dashboard/FindEmployee.tsx](../ui/dashboard/FindEmployee.tsx) |
| 0:45–0:55 | Patient dashboard — appointments, history, health tracking | [app/dashboard/patient/page.tsx](../app/dashboard/patient/page.tsx), [ui/dashboard/user/TrackHealthPage.tsx](../ui/dashboard/user/TrackHealthPage.tsx) |
| 0:55–1:05 | AI Agent / chat assistant | [ui/dashboard/user/Agent.tsx](../ui/dashboard/user/Agent.tsx), [fastapi/agent/agent.py](../fastapi/agent/agent.py) |
| 1:05–1:20 | Quick peek at backend (FastAPI docs / routes) | [fastapi/main.py](../fastapi/main.py), [fastapi/routes/routers.py](../fastapi/routes/routers.py) |
| 1:20–1:30 | End card — repo link / tech stack logos | — |

---

## 🗒️ Key Talking Points (reference)

- **What it is:** Full-stack hospital management system (patients, doctors, admins).
- **Frontend:** Next.js (App Router), React, Tailwind CSS.
- **Backend:** FastAPI (Python), REST APIs, LangGraph for AI workflows.
- **Database:** PostgreSQL (via Neon serverless / `pg`).
- **Auth:** NextAuth + JWT + bcrypt.
- **Media:** Cloudinary for image uploads.
- **AI Agent:** LangGraph-based assistant for patient guidance and health insights.
- **Roles:** Admin (manage employees/patients/appointments, analytics) and Patient
  (book appointments, view history, track health).
- **Roadmap:** Notifications/reminders, billing & payment integration.

---

## ✅ Recording Tips

1. Run both servers before recording: `npm run dev` (port 3001) and
   `uvicorn main:app --reload` (port 8000) inside `fastapi/`.
2. Pre-seed a demo patient and doctor so dashboards aren't empty on camera.
3. Keep cursor movement smooth; pause 1–2s on each screen so viewers can read.
4. Aim for ~2 sentences per screen to stay within the 90-second budget.
