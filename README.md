<div align="center">

<img src="assets/readme/hero.svg" width="100%" alt="TACC, the shop counter notebook, now smart: the list of cases with what needs attention, a reminder at the right time and a WhatsApp message ready in the client's language">

<h1>TACC</h1>

<p><b>Caderninho Digital: the counter notebook for shops that repair, order and follow up.</b></p>

<p>
  <img src="https://img.shields.io/badge/app-React%20%C2%B7%20TypeScript-2563eb?logo=react&logoColor=white" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/backend-Supabase%20%C2%B7%20Postgres-15803d?logo=supabase&logoColor=white" alt="Supabase and Postgres">
  <img src="https://img.shields.io/badge/PWA-iPad%20%C2%B7%20Mac%20%C2%B7%20phone-7c3aed" alt="Installable web app for iPad, Mac and phone">
  <img src="https://img.shields.io/badge/languages-EN%20%C2%B7%20IT%20%C2%B7%20PT%20%C2%B7%20ES-0f766e" alt="English, Italian, Portuguese and Spanish">
  <img src="https://img.shields.io/badge/tests-1700%2B%20automated%20checks-15803d" alt="More than 1,700 automated checks">
  <img src="https://img.shields.io/badge/status-pilot-6b7280" alt="Status: pilot">
</p>

**[See it in action](#in-30-seconds)** · **[What it does](#what-it-does)** · **[Under the hood](#under-the-hood)** · **[Website](#website)**

</div>

**TACC is a CRM for the counter of shops that repair, order and follow up**: appliances, electronics, phones, optics, bikes. Every customer waiting on a part, a repair, an answer about a purchase or the fix for a complaint becomes a **case**. The app shows what to do next, reminds the team at the right moment and has the WhatsApp message ready, in the client's language.

It runs on the **iPad** at the counter, on the shop's Mac and on phones. One company can have **several stores** and a **team** with roles.

<p align="center">
  <a href="assets/media/tour.mp4"><img src="assets/media/tour-poster.jpg" width="100%" alt="Watch the tour of TACC, a video of about 50 seconds"></a>
  <br><b>The tour in 50 seconds</b> — click the image to watch.
</p>

---

## In 30 seconds

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/readme/today.gif" width="100%" alt="On an iPhone: the list shows what needs attention first; an urgent complaint shows its next step, and the WhatsApp message comes out ready in Italian">
      <br><b>It tells you what to do now</b>
      <br>What needs you comes first. Each case shows its next step and a message in the client's language.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/readme/new-case.gif" width="100%" alt="On an iPhone: a new repair case with a ready-made template, name and phone; three follow-up reminders are set">
      <br><b>A new case in seconds</b>
      <br>Type, a ready-made template, name and phone. The follow-ups are planned for you.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/readme/swipe.gif" width="100%" alt="On an iPhone: swiping a case to the right resolves it, with Undo">
      <br><b>Swipe to close a case</b>
      <br>Right to resolve, left to delete. Everything can be undone.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/readme/languages.gif" width="100%" alt="The same screen in English, Italian, Portuguese and Spanish">
      <br><b>Four languages</b>
      <br>Each person uses the app in theirs; clients get messages in their own.
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/readme/ipad.gif" width="100%" alt="On the iPad: a reminder slides in and is snoozed for one hour; the list and the case sit side by side">
  <br><b>Reminders that don't slip</b> — done, later or open the case; list and case side by side on the iPad.
</p>

<p align="center">
  <img src="assets/readme/stats.gif" width="100%" alt="On the iPad: the shop's stats by week, month and all time">
  <br><b>The shop in numbers</b> — conversion, sales, repair time and where clients come from.
</p>

---

## What it does

<img src="assets/readme/journey.svg" width="100%" alt="From the counter to the after-sale call: the customer comes in; a case is created in seconds; the app plans the follow-ups; the message is ready in the client's language; the case is closed and a check-in is scheduled">

- **Four kinds of case**: special orders, repairs, sales leads and complaints, with the shop's own words.
- **"Needs attention" first**, always with the reason, and one clear next step per case.
- **Reminders and follow-up plans** that adapt to each case, on screen and as push notifications.
- **WhatsApp messages for every step**, in the client's language, formal or informal.
- **A tracking link and a printed receipt** with a QR code, so the client can follow their case.
- **Teams**: company, stores and people, with owner, manager and consultant roles.
- **Works when the shop's Wi-Fi drops**, and syncs by itself when it returns.
- **Your brand**: logo, colour, dark mode and a colour-blind mode.
- **Private by design**: sign-in by invitation, optional two-step login, each company's data kept apart by the database itself.

<sub>And more behind the counter: customer files, a waiting list by product, a data-retention and privacy centre. The complete feature list lives in the private repository.</sub>

---

## Under the hood

| Layer | Technology |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS, Radix UI |
| Backend | Supabase: Postgres with row-level security, auth with TOTP, storage, Edge Functions |
| Notifications | Web Push on a schedule |
| Quality | Unit tests, access rules tested against a real Postgres, Playwright in the browser, CI on every change |

There is no app server: **who can see what is decided by the database**, and every access rule is tested against a real Postgres. Installable as a PWA, in four languages, with an offline mode built for a shop counter.

The app's source code is private. A walkthrough is available on request.

---

## Website

This repository is also the product's website (`index.html`, plain HTML/CSS/JS, no cookies or tracking). See [DEPLOY.md](DEPLOY.md) to publish it.

---

<div align="center">

Built by **[Costanzo Annichini](https://www.linkedin.com/in/costanzo-annichini-53903b2b7/)** · Milano

<sub>© TACC. All rights reserved.</sub>

</div>
