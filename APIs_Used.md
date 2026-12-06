# APIs & Cloud Services Used in CWAMS

CWAMS uses a serverless architecture built on **Firebase Cloud Firestore APIs** and native **HTML5 Browser Web APIs** instead of a traditional backend server.

## 1. Firebase Cloud Firestore SDK APIs (`v9 compat`)
* **App Initialization API (`firebase.initializeApp`):** Authenticates and connects the web client to the `cwa-project-e327f` Firebase project.
* **Users Collection API (`db.collection("users")`):** Handles role-based user provisioning by the Administrator and credential verification for Faculty and Student logins.
* **Assignments Collection API (`db.collection("assignments")`):** Supports creating, querying (filtered by Branch, Year/Semester, and Section), and deleting assignments.
* **Submissions Collection API (`db.collection("submissions")`):** Manages real-time student solution uploads, submission timestamps, faculty grading, and feedback remarks.
* **Admin Settings API (`db.collection("settings").doc("adminConfig")`):** Stores and updates the Administrator access password.

## 2. Native Web Browser APIs
* **FileReader API (`FileReader.readAsDataURL`):** Converts uploaded Question and Solution PDF documents into Base64 strings for cloud storage and in-browser PDF previewing.
* **Blob & Object URL API (`new Blob`, `URL.createObjectURL`):** Dynamically generates and downloads student grade sheets as `.csv` files for faculty record-keeping.
*
