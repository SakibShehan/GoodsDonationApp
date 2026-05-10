# Goods Donation App

An Android application that connects donors and receivers of unused goods. Donors can post items they want to give away, and receivers can browse available donations and send requests.

---

## Features

- **Splash Screen** with app branding
- **User Authentication** via Firebase (Email & Password)
- **Role-based Login** — login as Donor or Receiver
- **Donor Dashboard**
  - Post donation items with name, description, category, and image
  - View personal donation history
  - View incoming requests from receivers
- **Receiver Dashboard**
  - Browse all available donated goods
  - View item details
  - Send a request for a specific item
- **Firebase Storage** for uploading item images
- **Firestore** for storing donations and requests

---

## Tech Stack

- **Language:** Java
- **Platform:** Android (Min SDK 24)
- **Backend:** Firebase (Auth, Firestore, Storage)
- **Build Tool:** Gradle (Kotlin DSL)

---

## Project Structure

```
app/src/main/java/com/example/donationapp/
├── splashscreen.java
├── loginactivity.java
├── register.java
├── DonorWelcome.java
├── Donate.java
├── DonorHistory.java
├── DonorRequests.java
├── recieverWelcome.java
├── ProductDetails1.java
└── MainActivity.java
```

---

## Getting Started

### Prerequisites

- Android Studio (Hedgehog or later)
- JDK 8+
- A Firebase project with **Authentication** and **Firestore** enabled

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/GoodsDonationApp.git
   ```

2. Open the project in Android Studio via **File → Open**

3. Wait for Gradle sync to complete

4. Replace `app/google-services.json` with your own from [Firebase Console](https://console.firebase.google.com)

5. In Firebase Console:
   - Enable **Authentication → Email/Password**
   - Create a **Firestore Database**
   - Enable **Firebase Storage**

6. Set Firestore rules for testing:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```

7. Run the app on an emulator or physical device

---

## Firestore Collections

| Collection  | Description                          |
|-------------|--------------------------------------|
| `donations` | Stores all donated items             |
| `requests`  | Stores receiver requests for items   |

---

=

---

