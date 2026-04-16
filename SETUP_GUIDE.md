# QUICK START GUIDE

## Step 1: Install Node.js
If you don't have Node.js installed:
1. Go to https://nodejs.org/
2. Download LTS version
3. Install it (follow the installer)

## Step 2: Navigate to Project Folder
```bash
cd "c:\Users\ssidd\OneDrive\Desktop\Prevent X AI\prevent-x-ai-frontend"
```

## Step 3: Install Dependencies
```bash
npm install
```

## Step 4: Set Up Firebase
1. Create free Firebase account: https://firebase.google.com/
2. Create new project called "PreventX AI"
3. Go to Project Settings (⚙️ icon) > General tab
4. Copy your Web SDK configuration
5. Open `src/services/firebase.js`
6. Replace the values in `firebaseConfig` object

## Step 5: Enable Firebase Features
1. In Firebase Console, go to **Authentication**
2. Click "Get Started"
3. Click "Email/Password"
4. Toggle "Email/Password" ON
5. Save

6. In Firebase Console, go to **Firestore Database**
7. Click "Create Database"
8. Choose "Start in test mode"
9. Select your region
10. Create

## Step 6: Run Development Server
```bash
npm run dev
```

## Step 7: Open in Browser
- Automatically opens at: http://localhost:5173
- Or manually open this URL in your browser

## Step 8: Test the App

### Test Signup:
1. Click "Sign up here" link
2. Enter any email: `test@example.com`
3. Enter password: `password123` (min 6 characters)
4. Confirm password: `password123`
5. Select age: `25`
6. Select gender: `Male`
7. Select diet: `Non-Vegetarian`
8. Click "Sign Up"
9. Should redirect to Dashboard

### Test Login:
1. Click "Login here" link
2. Enter email: `test@example.com`
3. Enter password: `password123`
4. Click "Login"
5. Should show Dashboard with your profile

### Test Logout:
1. Click "Logout" button
2. Should redirect to Login page

## Troubleshooting

**Error: "npm is not recognized"**
- Node.js not installed correctly
- Restart your computer after installing Node.js

**Error: Firebase config is invalid**
- Double-check your Firebase credentials in firebase.js
- Make sure you copied the correct API key

**Nothing appears on dashboard after login**
- Check browser console (F12 > Console tab)
- Make sure Firestore Database is created

## File Organization

```
prevent-x-ai-frontend/
├── src/
│   ├── pages/          # Page components (Login, Signup, Dashboard)
│   ├── services/       # Firebase setup and functions
│   ├── styles/         # CSS files for styling
│   ├── App.jsx         # Main routing
│   └── main.jsx        # Entry point
├── package.json        # Dependencies
├── vite.config.js      # Vite config
└── index.html          # Main HTML file
```

## Common Commands

```bash
npm install              # Install dependencies
npm run dev              # Start development server
npm run build            # Build for production
npm run preview          # Preview production build
```

---

**That's it! You're ready to go!**
