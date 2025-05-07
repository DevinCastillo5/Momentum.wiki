## Purpose
The purpose of this document is to outline the technical structure and components of Momentum, a fitness app designed to remove gym intimidation by offering structured workout plans, AI-guided instructions, gamified motivation, and a social space for users to share progress.

This document covers the overall system architecture, frontend and backend architectures, key technologies used, and how each component interacts to deliver a seamless user experience.

## Architectural Diagram: 

![Screenshot 2025-05-07 012214](https://github.com/user-attachments/assets/3b1590db-d034-4733-a49f-4d606efb9a4b)


# Frontend Architecture: 
The frontend of the Momentum is built using FlutterFlow, a visual development platform that simplifies the creation of UI components and app pages. This architecture is designed for modularity, scalability, and ease of collaboration among the development team.

# Major Components:

* Pages: Pages represent distinct screens or views within the app. Each page is composed of various widgets and layouts that define the user interface and interactivity.

* Widgets: FlutterFlow provides a set of core widgets to build the app’s interface. Key widgets include:

* Button Widget: Used for user interactions such as submitting forms or navigating between pages.

* TextField Widget: Allows users to input text, such as for login, registration, or data entry forms.

* ListView Widget: Displays a scrollable list of items, ideal for presenting data like user-generated content or app resources.

* UI Design: The visual design of the app is initially created using Figma, ensuring that the UI aligns with the app's brand and user experience goals. 

# Libraries & Tools:
FlutterFlow: The primary tool for developing the frontend, offering a drag-and-drop interface for building pages and widgets.
Figma: Used for designing and prototyping the UI before it is implemented in FlutterFlow.

# Interaction with Backend
The frontend communicates with the backend via API calls, sending and receiving data from Firebase services like Firestore and Firebase Authentication. For example, when a user logs in, the frontend interacts with Firebase Authentication to verify credentials and authenticate the user.

## Backend Architecture:

The backend of Momemtum leverages Firebase for key functionalities such as user authentication, data storage, and app analytics. Firebase tools used in the backend include Firestore (NoSQL database), Firebase Authentication, and Firebase Analytics.

# Key Components

* Firebase: The core platform for backend services, providing tools to manage user authentication, data storage, and analytics.
* Firestore: A NoSQL database that stores user data, app-related information, and various other content related to the app.
* Firebase Authentication: Handles user sign-ins, account creation, and identity verification.
* Firebase Analytics: Provides insights into app usage and user behavior, helping to track key metrics and improve user experience.

# User Authentication and Account Creation

* Purpose: To enable user sign-in and account creation.

* Tools: Firebase Authentication and Firestore.

* Firebase Authentication:

Verifies the user’s identity and redirects them to the app’s main page.
Methods supported: Email and Password authentication.
* Firestore:

* Stores key user information, such as:
* * Email
* * Username
* * Profile Photo URL
* * UID (User ID)
* * Account creation timestamp
* * User Satisfaction Rating
* * User Recommendation Rating
* * Other relevant information stored in Firestore includes:
User activities (e.g., button presses, page views).
Active users.
User retention rate.
Completion rates for key user paths (e.g., onboarding, registration).
Insights into the performance of specific buttons or features.

# Firebase Analytics

Firebase Analytics collects data on app usage, user interactions, and performance, including:

User activities (e.g., button presses, page views).
Active users and retention rates.
Completion rates for important user flows (e.g., onboarding, registration).
Insights into specific button or feature performance.









