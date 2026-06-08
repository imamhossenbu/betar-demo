# 📋 Betar Quesheet

A quesheet (cue sheet) management system built for **Betar Barishal** — Bangladesh Betar's Barishal radio station. Designed to streamline the creation, editing, organization, and printing of daily program cue sheets.

---

## 🚀 Live Demo

🔗 [betar-demo.vercel.app](https://betar-demo.vercel.app)

---

## ✨ Features

- 📝 **Create & Edit Quesheets** — Add, update, and delete cue entries with inline editing
- 🔀 **Drag & Drop Reordering** — Rearrange cue items intuitively using `@hello-pangea/dnd`
- 📅 **Bangla Calendar Support** — Schedule programs using the native Bangladeshi date system
- 🖨️ **Print Export** — Generate print-ready cue sheets directly from the browser
- 🔐 **Firebase Auth** — Secure login and user management
- ☁️ **Real-time Database** — Instant sync across sessions via Firebase
- 💾 **Offline Storage** — Local persistence using `localforage`
- 🎞️ **Smooth Animations** — Framer Motion transitions and Lottie loading states
- ✅ **Form Validation** — Robust input handling via React Hook Form
- 🔔 **Alert Dialogs** — Confirmation prompts powered by SweetAlert2

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 + Vite |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Routing | React Router DOM v7 |
| Auth & DB | Firebase v11 |
| Drag & Drop | @hello-pangea/dnd |
| Forms | React Hook Form |
| Animations | Framer Motion |
| Calendar | bangla-calendar |
| Print | react-to-print |
| Icons | Lucide React + React Icons |
| Alerts | SweetAlert2 |
| Lottie | @lottiefiles/dotlottie-react |
| HTTP | Axios |
| Offline | localforage |

---

## 📦 Getting Started

### Prerequisites

- Node.js v18+
- npm or yarn
- A Firebase project

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/betar-demo.git
cd betar-demo

# Install dependencies
npm install
```

### Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Authentication** (Email/Password) and **Firestore Database**.
3. Copy your Firebase config and create a `.env` file in the root:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

### Running Locally

```bash
npm run dev
```

Visit `http://localhost:5173` in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

---

## 📁 Project Structure

```
betar-demo/
├── public/
├── src/
│   ├── assets/          # Static assets & Lottie files
│   ├── components/      # Reusable UI components
│   ├── pages/           # Route-level page components
│   ├── hooks/           # Custom React hooks
│   ├── context/         # React context providers
│   ├── firebase/        # Firebase config & helpers
│   ├── types/           # TypeScript type definitions
│   └── main.tsx         # App entry point
├── .env                 # Environment variables (not committed)
├── index.html
├── vite.config.ts
└── package.json
```

---

## 🖨️ How to Print a Quesheet

1. Open or create a quesheet.
2. Arrange cue items in order using drag and drop.
3. Click the **Print** button.
4. Your browser's print dialog will open with a formatted, print-ready layout.

---

## 🌐 Deployment

This project is deployed on **Vercel**. To deploy your own:

```bash
npm install -g vercel
vercel
```

Make sure to add your `.env` variables in the Vercel project settings under **Environment Variables**.

---

## 📄 License

This project is private and intended for internal use by **Betar Barishal**. All rights reserved.

---

## 🙌 Acknowledgements

Built with ❤️ for Bangladesh Betar, Barishal — serving the airwaves of the Barishal division.
