# LipiBook

## Run on a new laptop

Install Node.js 22 or 24 with npm. From PowerShell, clone the project and install both apps.

```powershell
git clone https://github.com/withonly-sujal/Lipibook_Final_BackE.git
cd Lipibook_Final_BackE
npm ci
npm ci --prefix backend
```

**If you have the working laptop**, privately copy its root `.env.local` and `backend/.env` to the same locations on the new laptop. The working backend configuration already contains the correctly formatted private key. Copy the files as-is and skip to “Start both apps”.

**If you are setting up credentials from scratch**, create your local files from the templates.

```powershell
Copy-Item .env.local.example .env.local
Copy-Item backend/.env.example backend/.env
```

1. In [Firebase Console](https://console.firebase.google.com/), select the project that owns the accounts you want to use (`modilipi` for the existing app). Under **Project settings → General → Your apps**, copy the web app config values into the corresponding `NEXT_PUBLIC_FIREBASE_*` fields in the root `.env.local`. For a new Firebase project, enable Email/Password under Authentication and create the default Firestore database.
2. Under **Project settings → Service accounts**, download the service account JSON or use your existing download. Copy the entire file into the cloned project's `backend` folder and name it exactly `serviceAccountKey.json`. The backend reads this file directly, preserving the private key formatting. Leave the three Firebase credential fields in `backend/.env` empty when using the JSON file.
3. In `backend/.env`, set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` to the matching pair from your [Razorpay Test Mode dashboard](https://dashboard.razorpay.com/).

## Start both apps

In one terminal at the project root, start the API.

```powershell
cd backend
npm run dev
```

Open [the backend health check](http://localhost:5000/health). It should return JSON with `success: true`. In a second terminal at the project root, run `npm run dev` and open [the frontend](http://localhost:3000).

If the backend reports `EADDRINUSE` and another app occupies port 5000, set `PORT=5001` in `backend/.env` and `NEXT_PUBLIC_API_URL=http://localhost:5001/api` in the root `.env.local`. Restart both apps and use port 5001 for the health check.
