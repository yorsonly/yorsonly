<div align="center">
  <img src="assets/header.gif" alt="Animated black hole at the center of a starfield, with a glowing orange accretion disk slowly swirling around it." width="100%" />
  <br />
  <br />
  <a href="https://hipos-abarquez-yohann-g8-xmbf.onrender.com/"><img src="https://img.shields.io/badge/HIPOS-live%20demo-FFB000?style=for-the-badge&labelColor=0F1A28" alt="Open the HIPOS live demo" /></a>
  <a href="https://github.com/yorsonly?tab=repositories"><img src="https://img.shields.io/badge/All-repositories-FFB000?style=for-the-badge&labelColor=0F1A28" alt="Browse all repositories" /></a>
</div>

<br />

I'm Yohann, a 3rd-year BSIT student. I build web systems for campus workflows, like cleanup reports and consultation queues, and I write tests to check they hold up.

<img src="assets/divider.gif" alt="" width="100%" height="16" />

## Projects

Open **What it does** on a card to see the details.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/yorsonly/HIPOS-Abarquez-Yohann-G8">HIPOS</a></h3>
      <p>Campus cleanup accountability system with photo evidence.</p>
      <details>
        <summary>What it does</summary>
        <br />
        Organizers create events and assign cleanup areas. Members record waste and upload photos. Reviewers approve or return each submission.
        <br /><br />
        <b>Built with:</b> Python, Django, PostgreSQL on Supabase, deployed on Render
        <br />
        <b>Also has:</b> role-based dashboards and an automated test suite
        <br /><br />
        <a href="https://hipos-abarquez-yohann-g8-xmbf.onrender.com/">Live demo</a> &nbsp;|&nbsp; <a href="https://github.com/yorsonly/HIPOS-Abarquez-Yohann-G8">Source</a>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/andreyaii/WILQ">WILQ</a></h3>
      <p>Consultation booking and real-time queue system. Team of three.</p>
      <details>
        <summary>What it does</summary>
        <br />
        Student groups book open consultation slots without double-booking and see their queue position and estimated wait. Moderators remove invalid bookings, and instructors start, pause, and end sessions.
        <br /><br />
        <b>My part:</b> student booking and queue tracking
        <br /><br />
        <a href="https://github.com/andreyaii/WILQ">Source</a> (hosted on a teammate's account)
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/andreyaii/Technopreneurship-Tracker">Technopreneurship Tracker</a></h3>
      <p>Frontend prototype for tracking project deliverables.</p>
      <details>
        <summary>What it does</summary>
        <br />
        Students log in to see which requirements are not started, in progress, or completed, with a progress percentage. Mock data sits behind a service layer so a real backend can replace it later.
        <br /><br />
        <b>Built with:</b> React, Vite, Tailwind CSS
        <br /><br />
        <a href="https://github.com/andreyaii/Technopreneurship-Tracker">Source</a> (team repository)
        <!-- Add a "My part:" line here once you decide what to claim. -->
      </details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/andreyaii/TekCon-2026">TekCon 2026</a></h3>
      <p>Project showcase and evaluation system.</p>
      <details>
        <summary>What it does</summary>
        <br />
        Students browse projects and submit ratings. Admins see rating analytics, with scores stored in Google Sheets and served through Google Apps Script.
        <br /><br />
        <b>Built with:</b> React, Vite, Google Apps Script
        <br /><br />
        <a href="https://github.com/andreyaii/TekCon-2026">Source</a> (team repository)
        <!-- Add a "My part:" line here once you decide what to claim. -->
      </details>
    </td>
  </tr>
</table>

<img src="assets/divider.gif" alt="" width="100%" height="16" />

## Stack

<details open>
  <summary><b>Languages in my repositories</b></summary>
  <br />
  <img src="https://img.shields.io/badge/Python-0F1A28?style=flat-square&logo=python&logoColor=FFB000" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-0F1A28?style=flat-square&logo=javascript&logoColor=FFB000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/C++-0F1A28?style=flat-square&logo=cplusplus&logoColor=FFB000" alt="C++" />
</details>

<details>
  <summary><b>Tools behind HIPOS</b></summary>
  <br />
  <img src="https://img.shields.io/badge/Django-0F1A28?style=flat-square&logo=django&logoColor=FFB000" alt="Django" />
  <img src="https://img.shields.io/badge/PostgreSQL-0F1A28?style=flat-square&logo=postgresql&logoColor=FFB000" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-0F1A28?style=flat-square&logo=supabase&logoColor=FFB000" alt="Supabase" />
  <img src="https://img.shields.io/badge/Render-0F1A28?style=flat-square&logo=render&logoColor=FFB000" alt="Render" />
  <img src="https://img.shields.io/badge/Git-0F1A28?style=flat-square&logo=git&logoColor=FFB000" alt="Git" />
</details>

<img src="assets/divider.gif" alt="" width="100%" height="16" />

## How I test

I'm studying Testing and Quality Assurance, and I apply it in my own projects. The HIPOS test suite runs with `python manage.py test` and covers:

- Account registration and role access
- Cleanup submission validation and ownership rules
- Deletion rules, reviewer decisions, and resubmission
- Custom error pages and photo-file cleanup
