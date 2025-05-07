# Purpose
The database schema defines how data is structured, stored, and accessed within the Momentum app. Using Google Firestore ensures a flexible, scalable, real-time database that supports smooth syncing between user devices and backend servers. This section details the collections, documents, fields, data types, and relationships between components, ensuring consistency and reliability in the app's functionality.'
## Database Diagram:
![Screenshot 2025-05-07 013613](https://github.com/user-attachments/assets/236924c6-f77b-4c7f-9434-336af0faaef7)



## Collections and Documents

### Users Collection
Each document represents a specific workout plan.

### Users

* Purpose: Stores information about individual user accounts. Each document represents one user.
* Document ID: The uid generated automatically by Firebase Authentication.
* Document structure:
```json
{
  "created_time": "October 24, 2024 at 2:59:45 PM UTC-4",
  "display_name": "example name",
  "email": "example@gmail.com",
  "photo_url": "https://example.com/profile.jpg",
  "recommendation_rating": 7,
  "satisfaction_rating": 5,
  "uid": "exampleUID123"
}
```
### userPosts
* Purpose: Contains posts made by users, such as comments or reviews about products.
* Document ID: Auto-generated unique ID for each post.
* Document structure:
```json
{
  "content": "This is a sample post content.",
  "created_time": "October 24, 2024 at 3:04:21 PM UTC-4",
  "deleted": false,
  "image_url": "https://example.com/images/post.jpg",
  "itemID": "1234567890",
  "likes": 10,
  "timestamp": "October 24, 2024 at 3:04:21 PM UTC-4",
  "userID": "exampleUID123",
  "userName": "example name",
  "userPhoto": "https://example.com/profile.jpg"
}

```

### Badges
* Purpose: Tracks achievements or milestones earned by users.
* Document ID: Auto-generated ID or badge ID.
* Document structure:
```json
{
  "badge_name": "Eco Warrior",
  "description": "Scanned 10 eco-friendly items.",
  "earned_time": "October 24, 2024 at 4:10:00 PM UTC-4",
  "icon_url": "https://example.com/icons/eco_warrior.png",
  "user": "/users/exampleUID123"
}

```
### Workout

* Purpose: Stores data related to user-submitted workouts or fitness logs.
* Document ID: Auto-generated ID for each workout entry.
* Document structure:
```json
{
  "activity_type": "Cycling",
  "duration_minutes": 45,
  "calories_burned": 400,
  "timestamp": "October 24, 2024 at 5:15:00 PM UTC-4",
  "user": "/users/exampleUID123",
  "notes": "Evening ride around the neighborhood."
}

```