## Backend Services Documentation
## Purpose  
This document details the configuration and usage of various backend services integrated into the **Momentum** app. These services include Authentication, Cloud Functions, Database Security, Metrics/Analytics, and Remote Configuration.

---

## Authentication

**Purpose:**  
Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

### Authentication Usage  
Authentication is used to verify user credentials during the login process and to enable secure account management features within the app.

### Authentication Methods  
- **Email/Password:**  
  Momentum uses Firebase's email/password authentication system. Users can securely register and sign in with email credentials.

- **Google Sign-In:** *(if applicable)*  
  Allows users to sign in using their Google account for faster access and better user experience.

### Custom Authentication Rules  
No custom authentication rules are specified beyond the default Firebase Authentication settings.

---

## Cloud Functions

**Purpose:**  
Describes the cloud functions that support the app’s dynamic and server-side features, including trigger mechanisms and deployment methods.

### Cloud Function: `getUserProgress`  
Fetches the current progress of a user from Firestore to update the dashboard or weekly report screens.

**Function Trigger:**  
Triggered when the user opens the "Progress Tracker" screen or requests a summary update.

**Cloud Function Code:**
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');

if (!admin.apps.length) {
  admin.initializeApp();
}

exports.getUserProgress = functions.https.onRequest(async (req, res) => {
  const userId = req.query.userId;

  try {
    const progressRef = admin.firestore().collection('userProgress').doc(userId);
    const doc = await progressRef.get();

    if (!doc.exists) {
      res.status(404).json({ error: 'No progress found for user' });
      return;
    }

    res.status(200).json(doc.data());
  } catch (error) {
    console.error("Error fetching user progress:", error);
    res.status(500).json({ error: 'Internal server error' });
  }
});
```


## Database Security
Where it's set:

* Managed through FlutterFlow and Firebase Console.

## Metrics/Analysis:
* Net Promoter Score: Stored in Firestore Database after the user completes 3 workouts and rates the app.

* Adoption: Tracked via Firebase Authentication signups.

* Daily Active Users (DAU): Measured using Google Analytics for Firebase (connected through Firebase backend).

* Retention: Detected when an existing user loads the homepage; tracked with Firebase Analytics.

* Click Through Rate (CTR): Tracked through Google Analytics custom events during the account creation process.

* Average Workouts Completed: Sent via a custom function as a Google Analytics event, using backend processing.