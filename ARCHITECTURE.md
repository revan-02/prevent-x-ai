# PreventX AI - Architecture & Flow Diagrams

## 1. APPLICATION FLOW DIAGRAM

```
                         START
                          ↓
                    Load App.jsx
                          ↓
                   Is User Logged In?
                    ↙          ↘
                 YES            NO
                  ↓              ↓
             Dashboard      Login Page
              ↙  ↓  ↘         ↙    ↘
        Profile View   Logout   Login  Signup
             ↓         ↓        ↓      ↓
         Show Data   Logout  Validate Enter Data
             ↓         ↓        ↓      ↓
          [Data]  [Clear]   Firebase Profile
                            Create  ↓
                              ↓   Store
                           Auth    ↓
                             ↓  Firestore
                          Dashboard  ↓
                                  Dashboard
```

---

## 2. COMPONENT HIERARCHY

```
App.jsx (Router Setup)
  ├── Routes
  │   ├── /login → Login.jsx
  │   │   └── Uses: loginUser()
  │   │
  │   ├── /signup → Signup.jsx
  │   │   └── Uses: signupUser()
  │   │
  │   ├── /dashboard → Dashboard.jsx
  │   │   ├── Uses: auth.onAuthStateChanged()
  │   │   ├── Uses: getUserProfile()
  │   │   └── Uses: logoutUser()
  │   │
  │   └── * → Redirect to /login
  │
  └── firebase.js (Services)
      ├── signupUser()
      ├── loginUser()
      ├── logoutUser()
      ├── getUserProfile()
      └── onAuthChange()
```

---

## 3. DATA FLOW - SIGNUP

```
┌─────────────────────────────────────────────────────┐
│                  USER FILLS FORM                     │
│  Email: test@example.com                            │
│  Password: password123                              │
│  Age: 25                                            │
│  Gender: Male                                       │
│  Diet: Non-Vegetarian                              │
└────────────────────┬────────────────────────────────┘
                     ↓
        ┌─────────────────────────────┐
        │  Form Validation Check      │
        │ ✓ All fields filled         │
        │ ✓ Password >= 6 chars       │
        │ ✓ Passwords match           │
        │ ✓ Age 1-150                 │
        └────────────┬────────────────┘
                     ↓
     ┌───────────────────────────────────┐
     │ Call: signupUser()                │
     │ (from firebase.js)                │
     └────────────┬──────────────────────┘
                  ↓
     ┌──────────────────────────────┐
     │ Firebase Authentication      │
     │ createUserWithEmailAndPassword
     │ (Creates account in Firebase)│
     └────────────┬─────────────────┘
                  ↓
     ┌──────────────────────────────┐
     │ Firebase Firestore Database  │
     │ setDoc(users/{uid}, {        │
     │   email,                     │
     │   age,                       │
     │   gender,                    │
     │   dietPreference,            │
     │   createdAt,                 │
     │   lastLogin                  │
     │ })                           │
     └────────────┬─────────────────┘
                  ↓
     ┌──────────────────────────────┐
     │  Return: {                   │
     │    success: true,            │
     │    user: userObject          │
     │  }                           │
     └────────────┬─────────────────┘
                  ↓
     ┌──────────────────────────────┐
     │ Clear Form Fields            │
     │ User Auto-Logged In          │
     │ Redirect to /dashboard       │
     └──────────────────────────────┘
```

---

## 4. DATA FLOW - LOGIN

```
┌──────────────────────────────┐
│  USER ENTERS CREDENTIALS     │
│  Email: test@example.com     │
│  Password: password123       │
└────────────┬─────────────────┘
             ↓
    ┌────────────────────┐
    │ Validate Inputs    │
    │ (not empty)        │
    └────────┬───────────┘
             ↓
    ┌──────────────────────────┐
    │ Call: loginUser()        │
    │ (from firebase.js)       │
    └────────┬─────────────────┘
             ↓
    ┌──────────────────────────┐
    │ Firebase Auth            │
    │ signInWithEmailAndPassword
    │ (Verifies credentials)   │
    └────────┬─────────────────┘
             ↓
    ┌──────────────────────────┐
    │ Success?                 │
    ├────────┬────────────────┤
    │  YES   │     NO         │
    └───┬────┴─────┬──────────┘
        ↓          ↓
    Update      Show Error
    lastLogin   Message
    in DB        ↓
    ↓          Return Failed
    Return      ↓
    Success    Stay on Login
    ↓
    Redirect
    to Dashboard
```

---

## 5. DATA FLOW - DASHBOARD ACCESS

```
┌────────────────────────────┐
│ User Navigates to          │
│ /dashboard                 │
└────────────┬───────────────┘
             ↓
┌────────────────────────────────────┐
│ Dashboard.jsx mounts               │
│ useEffect runs:                    │
│ auth.onAuthStateChanged(user => {})│
└────────────┬───────────────────────┘
             ↓
    ┌────────────────────────┐
    │ Is user !== null?      │
    ├────────┬───────────────┤
    │  YES   │      NO       │
    └───┬────┴────┬──────────┘
        ↓         ↓
    Get Profile  Redirect
    from         to /login
    Firestore    (not authed)
    ↓
    Display
    Profile Info
    ↓
    Show Dashboard
    with Logout btn
```

---

## 6. FIRESTORE DATABASE STRUCTURE

```
Firestore Database: "users" Collection

users/
├── {userId_1}/
│   ├── email: "test@example.com"
│   ├── age: 25
│   ├── gender: "male"
│   ├── dietPreference: "non-vegetarian"
│   ├── createdAt: 2024-02-14 10:30:00
│   └── lastLogin: 2024-02-14 14:45:00
│
├── {userId_2}/
│   ├── email: "user@example.com"
│   ├── age: 30
│   ├── gender: "female"
│   ├── dietPreference: "vegetarian"
│   ├── createdAt: 2024-02-13 09:15:00
│   └── lastLogin: 2024-02-14 12:20:00
│
└── {userId_3}/
    ├── email: "another@example.com"
    ├── age: 28
    ├── gender: "other"
    ├── dietPreference: "non-vegetarian"
    ├── createdAt: 2024-02-12 16:00:00
    └── lastLogin: 2024-02-14 08:30:00
```

---

## 7. AUTHENTICATION STATE MANAGEMENT

```
Firebase Auth System

┌─────────────────────────────────┐
│  onAuthStateChanged()           │
│  (Listens for auth changes)     │
└──────────────┬──────────────────┘
               ↓
        ┌──────────────┐
        │ User Object: │
        │  uid         │
        │  email       │
        │  ... etc     │
        └──────┬───────┘
               ↓
    ┌──────────────────────────┐
    │ In Dashboard.jsx:        │
    │                          │
    │ if (user) {              │
    │   Load Profile           │
    │   Show Dashboard         │
    │ } else {                 │
    │   Redirect to Login      │
    │ }                        │
    └──────────────────────────┘
```

---

## 8. FILE DEPENDENCIES

```
App.jsx
  ├── depends on: react-router-dom
  ├── imports: Login.jsx
  ├── imports: Signup.jsx
  └── imports: Dashboard.jsx

Login.jsx
  ├── depends on: React, react-router-dom
  └── imports: firebase.js (loginUser)

Signup.jsx
  ├── depends on: React, react-router-dom
  └── imports: firebase.js (signupUser)

Dashboard.jsx
  ├── depends on: React, react-router-dom
  ├── imports: firebase.js (auth, logoutUser, getUserProfile)
  └── depends on: Firestore

firebase.js
  ├── depends on: Firebase SDK
  ├── functions: signupUser
  ├── functions: loginUser
  ├── functions: logoutUser
  ├── functions: getUserProfile
  └── functions: onAuthChange

CSS Files
  ├── Auth.css (used by Login & Signup)
  ├── Dashboard.css (used by Dashboard)
  └── index.css (used globally)
```

---

## 9. ROUTING TABLE

```
Route          Component     Access Level    Action
───────────────────────────────────────────────────────
/              Redirect      Public          → /login
/login         Login         Public          Email/Password
/signup        Signup        Public          Create Account
/dashboard     Dashboard     Protected       View Profile
/*             Redirect      Public          → /login
```

---

## 10. FORM VALIDATION FLOW

```
Form Submission
      ↓
e.preventDefault()
      ↓
Check: All fields filled?
      ↙           ↘
    NO            YES
    ↓             ↓
Show Error    Password >= 6?
              ↙           ↘
            NO            YES
            ↓             ↓
        Show Error    Passwords match?
                      ↙           ↘
                    NO            YES
                    ↓             ↓
                Show Error    Age valid?
                              ↙       ↘
                            NO        YES
                            ↓         ↓
                        Show Error  Call Firebase
                                    Function
                                    ↓
                                Return Result
```

---

This documentation helps visualize:
- **Application flow** from user perspective
- **Component structure** and dependencies  
- **Data movement** through the system
- **Authentication process** step-by-step
- **Database structure** in Firestore
- **Routing** between pages
- **Form validation** logic
