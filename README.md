# PreventX AI - Frontend Authentication Module

This is the frontend authentication module for PreventX AI, a preventive health web application. Built with **React + Vite** and **Firebase Authentication**.

## Project Structure

```
prevent-x-ai-frontend/
├── src/
│   ├── pages/
│   │   ├── Login.jsx          # Login page component
│   │   ├── Signup.jsx         # Signup page component
│   │   └── Dashboard.jsx      # Protected dashboard page
│   ├── services/
│   │   └── firebase.js        # Firebase authentication setup and functions
│   ├── styles/
│   │   ├── index.css          # Global styles
│   │   ├── Auth.css           # Login & Signup page styles
│   │   └── Dashboard.css      # Dashboard page styles
│   ├── components/            # For future reusable components
│   ├── App.jsx                # Main app routing
│   └── main.jsx               # React entry point
├── public/                     # Static files
├── index.html                 # HTML entry point
├── package.json              # Project dependencies
├── vite.config.js            # Vite configuration
├── .gitignore                # Git ignore rules
└── README.md                 # This file
```

## Installation & Setup

### Prerequisites
- **Node.js** (version 14 or higher)
- **npm** or **yarn** package manager
- **Firebase Account** (for authentication)

### Step 1: Install Dependencies

Navigate to the project folder and install all required packages:

```bash
cd prevent-x-ai-frontend
npm install
```

This will install:
- `react` & `react-dom` - React library
- `react-router-dom` - Routing library
- `firebase` - Firebase SDK for authentication
- `vite` & related tools - Build tool and bundler

### Step 2: Configure Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project called "PreventX AI" or use an existing one
3. Go to **Project Settings** (bottom left corner)
4. Copy your Firebase configuration

4. Open `src/services/firebase.js` and replace the placeholder values:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

5. In Firebase Console, enable **Email/Password Authentication**:
   - Go to **Authentication** > **Sign-in method**
   - Enable "Email/Password"

6. Create a **Firestore Database**:
   - Go to **Firestore Database**
   - Click "Create Database"
   - Start in test mode (for development)

### Step 3: Run the Development Server

```bash
npm run dev
```

The application will start at `http://localhost:5173`

### Step 4: Build for Production

When ready to deploy:

```bash
npm run build
```

This creates an optimized build in the `dist/` folder.

---

## How Authentication Flow Works

### 1. **Signup Flow**
```
User enters: email, password, age, gender, diet preference
     ↓
Form validates all inputs
     ↓
Calls signupUser() from firebase.js
     ↓
Firebase creates user account in Authentication
     ↓
User profile stored in Firestore database
     ↓
User automatically logged in
     ↓
Redirect to Dashboard
```

### 2. **Login Flow**
```
User enters: email, password
     ↓
Form validates inputs
     ↓
Calls loginUser() from firebase.js
     ↓
Firebase verifies credentials
     ↓
Update last login timestamp in Firestore
     ↓
Redirect to Dashboard
```

### 3. **Dashboard Protection**
```
User navigates to /dashboard
     ↓
Dashboard component checks: Is user logged in?
     ↓
If YES → Load and display profile
If NO → Redirect to login page
```

### 4. **Logout Flow**
```
User clicks "Logout" button
     ↓
Calls logoutUser() from firebase.js
     ↓
Firebase signs out user
     ↓
Clear profile data
     ↓
Redirect to login page
```

---

## File Descriptions

### `src/services/firebase.js`
- **signupUser(email, password, userProfile)** - Creates new user account and stores profile
- **loginUser(email, password)** - Authenticates user and updates last login
- **logoutUser()** - Signs out the current user
- **getUserProfile(userId)** - Retrieves user profile from Firestore
- **onAuthChange(callback)** - Monitors login/logout status

### `src/pages/Login.jsx`
- Simple login form with email and password fields
- Validates inputs before submission
- Shows error messages for invalid credentials
- Links to signup page for new users

### `src/pages/Signup.jsx`
- Registration form with:
  - Email and password fields
  - Password confirmation
  - Age, Gender, Diet preference dropdowns
- Validates all inputs (password length, age range, matching passwords)
- Creates user account and stores profile data
- Automatically logs in user after signup

### `src/pages/Dashboard.jsx`
- Protected page (redirects to login if not authenticated)
- Displays user profile information
- Shows email, age, gender, diet preference
- Logout button
- Placeholder for future features

### `src/App.jsx`
- Main routing component
- Defines all page routes
- Redirects to login by default

### Styling Files
- **Auth.css** - Modern gradient background, form styling
- **Dashboard.css** - Card-based layout, responsive design
- **index.css** - Global styles and resets

---

## Features Implemented

✅ User signup with profile data (age, gender, diet preference)
✅ User login with email & password
✅ Protected dashboard (requires authentication)
✅ User profile display
✅ Logout functionality
✅ Error handling & validation
✅ Firestore data storage
✅ Clean, commented code
✅ Simple CSS styling (no frameworks)
✅ Responsive design

---

## Features NOT Included (As Per Requirements)

❌ Health metrics or AI logic
❌ Medical diagnosis
❌ Treatment recommendations
❌ OCR functionality
❌ Backend code
❌ TypeScript
❌ Material UI or Tailwind CSS

---

## Available Routes

| Route | Component | Access |
|-------|-----------|--------|
| `/` | Redirects to `/login` | Public |
| `/login` | Login page | Public |
| `/signup` | Signup page | Public |
| `/dashboard` | Dashboard page | Protected (logged-in users only) |

---

## Troubleshooting

### Error: "Firebase is not defined"
- Make sure you've configured Firebase credentials in `firebase.js`

### Error: "Cannot read property 'uid' of null"
- User session has expired or not authenticated
- Redirect logic in Dashboard should catch this

### Password validation errors
- Firebase requires minimum 6 characters
- Check password confirmation matches

### Firestore not saving data
- Enable Firestore Database in Firebase Console
- Check Database Rules allow read/write

---

## Next Steps

Once authentication is working:
1. Create backend API for health data
2. Add user profile edit functionality
3. Create health data input forms
4. Build analysis & recommendations module
5. Add data visualization

---

## Technology Stack

| Technology | Purpose |
|-----------|---------|
| React 18 | UI framework |
| Vite | Build tool & dev server |
| Firebase | Authentication & database |
| React Router | Page routing |
| CSS | Styling |

---

## License

Educational project for academic purposes.

---

**Created for PreventX AI - Preventive Health Platform**
