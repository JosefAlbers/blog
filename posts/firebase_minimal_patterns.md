# Firebase Minimalist Patterns (Client-Side Only)

A reference for building serverless apps (Todo lists, Comment systems) using Firebase v11+ with pure JavaScript modules. No build tools, no backend server.

## 1. The Boilerplate
Use `<script type="module">`. Import only what is needed to keep it lightweight.

```javascript
import { initializeApp } from "[https://www.gstatic.com/firebasejs/11.2.0/firebase-app.js](https://www.gstatic.com/firebasejs/11.2.0/firebase-app.js)";
import { getFirestore, collection, addDoc, getDocs, updateDoc, deleteDoc, doc, query, where, orderBy, serverTimestamp, getCountFromServer } from "[https://www.gstatic.com/firebasejs/11.2.0/firebase-firestore.js](https://www.gstatic.com/firebasejs/11.2.0/firebase-firestore.js)";
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, onAuthStateChanged } from "[https://www.gstatic.com/firebasejs/11.2.0/firebase-auth.js](https://www.gstatic.com/firebasejs/11.2.0/firebase-auth.js)";

const firebaseConfig = {
    // Copy from Firebase Console -> Project Settings -> General -> Web App
    apiKey: "AIzaSy...",
    projectId: "your-project-id",
    // ... rest of config
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth();
```

## 2. Authentication Flow

Handle state changes globally rather than checking `currentUser` manually on page load.

```javascript
// The "Traffic Cop" - runs automatically on load and login/logout
onAuthStateChanged(auth, (user) => {
    if (user) {
        console.log("Logged in as:", user.uid, user.email);
        // Toggle UI elements, load data
    } else {
        console.log("Guest mode");
        // Show login buttons
    }
});

// Actions
const login  = (email, pass) => signInWithEmailAndPassword(auth, email, pass);
const signup = (email, pass) => createUserWithEmailAndPassword(auth, email, pass);
const logout = () => signOut(auth);
```

## 3. Database: Writing Data

Always use `serverTimestamp()` for sorting. Do not rely on client clocks.

```javascript
await addDoc(collection(db, "collection_name"), {
    text: "some content",
    userId: auth.currentUser.uid, // Link data to user
    status: "pending",
    createdAt: serverTimestamp()  // Critical for ordering
});
```

## 4. Database: Reading & Sorting

**The "Index-Free" Strategy:**
To avoid manually building composite indexes in the Firebase Console for every query, avoid combining `where()` with `orderBy()` in the request. Sort in JavaScript instead.

```javascript
// 1. Fetch raw data (Filtered only by equality)
const q = query(
    collection(db, "comments"), 
    where("postSlug", "==", "my_post_id") 
    // Adding orderBy() here often causes "Missing Index" errors
);

const snapshot = await getDocs(q);
const items = [];

// 2. Extract data
snapshot.forEach(doc => {
    items.push({ id: doc.id, ...doc.data() });
});

// 3. Sort Client-Side (Newest Last)
items.sort((a, b) => {
    const timeA = a.createdAt ? a.createdAt.seconds : 0;
    const timeB = b.createdAt ? b.createdAt.seconds : 0;
    return timeA - timeB; 
});
```

## 5. The Admin Logic (Frontend + Security Rules)

We do not use a dedicated "Admin Claim" (which requires a backend). We hardcode the Admin UID.

**Frontend Check (UI Only):**

```javascript
const ADMIN_UID = "your_actual_firebase_uid_string";
const isAdmin = auth.currentUser && auth.currentUser.uid === ADMIN_UID;

if (isAdmin) {
    // Show delete/approve buttons
}
```

**Security Rules (The Real Protection):**
Go to Firebase Console -> Firestore -> Rules.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /comments/{commentId} {
      
      // ADMIN UID HARDCODED HERE
      // Prevents hackers from faking admin even if they change JS variables
      allow write: if request.auth != null && request.auth.uid == 'YOUR_ADMIN_UID';

      // Standard User: Can create, can read OWN data (for quotas)
      allow create: if request.auth != null;
      allow read: if resource.data.status == 'approved' 
                  || (request.auth != null && request.auth.uid == resource.data.userId)
                  || (request.auth != null && request.auth.uid == 'YOUR_ADMIN_UID');
    }
  }
}
```

## 6. Rate Limiting (Quotas)

Prevent spam by counting documents before allowing a write.

```javascript
const q = query(collection(db, "comments"), where("userId", "==", user.uid));

// Server-side count (Cost efficient: counts as 1 read roughly)
const snapshot = await getCountFromServer(q);

if (snapshot.data().count >= 10) {
    throw new Error("Quota exceeded");
}
```

## 7. Deployment Checklist

1. **Hosting:** GitHub Pages (Settings -> Pages -> Source: main).
2. **Auth Domain:** *Critical Step.*
* Go to Firebase Console -> Authentication -> Settings -> Authorized Domains.
* Add `yourusername.github.io`.
* If you skip this, Login will fail.
