<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Betar Quesheet screenshots">

# Betar Quesheet

**Cue sheets for Bangladesh Betar's Barishal radio station**

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">
<img src="https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router">
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">

<a href="https://betar-demo.vercel.app"><b>Live site</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/betar-server"><b>betar-server</b></a>

</div>

---

## Features

- Create, edit and delete cue entries for regular and special programs
- Drag and drop to change the running order
- Bangla dates and a Bangla interface
- Daily schedule and report pages, laid out for printing
- Song records, and user management for admins
- Firebase sign-in, with data served by the [Betar API](https://github.com/imamhossenbu/betar-server)

## Run locally

```bash
git clone https://github.com/imamhossenbu/betar-demo.git
cd betar-demo
```

Create a `.env` file with your own values:

```env
VITE_apiKey=
VITE_authDomain=
VITE_projectId=
VITE_storageBucket=
VITE_messagingSenderId=
VITE_appId=
VITE_measurementId=
```

Then start it:

```bash
npm install
npm run dev
```
