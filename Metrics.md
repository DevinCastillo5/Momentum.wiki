# Metrics Description - HEART Framework
The HEART framework is a set of metrics designed to measure user experience (UX) and the overall success of a product. Introduced by Google, it provides structure and clarity for evaluating both qualitative and quantitative aspects of product usage. The framework focuses on five key areas: Happiness, Engagement, Adoption, Retention, and Task Success.
## Happiness
Measures user satisfaction and perception of app quality.
### Key Metric:
* Net Promoter Score (NPS):
After a user completes the "Golden Path" (3 workouts), a popup prompts them to rate the app from 1–10.
### Data Storage and Collection:
* The NPS score is stored in the recommendation_rating field of the user's document in the users collection.

* The score is calculated by subtracting the percentage of detractors (0–6) from promoters (9–10).

## Engagement
Evaluates how actively users interact with the app.
### Key Metric:
* Daily Active Users (DAU):
Tracked using Google Analytics for Firebase, which logs unique users engaging with the app daily.

* Average Workouts Completed:
Every time a user clicks the “Finish Workout” button, a custom event is triggered in Firebase Analytics.
### Data Storage and Collection:
* workout collection documents store details like duration, date, and user_id.

* Firebase aggregates the total workouts completed and computes per-user averages via the custom event.

## Adoption
Measures how many new users start using the app.
### Key Metrics:
* Authentication Signups:
Automatically tracked in Firebase Analytics when new users register.

* Click-Through Rate (CTR)
Measured based on the percentage of users who click through from the registration screen to account creation.
### Data Storage and Collection:
* CTR is captured using custom events on the registration and account creation screens.

## Retention
Tracks how well the app keeps users coming back.
### Key Metric:
* Homepage Load Event:
Each time an existing user opens the homepage, a custom retention event is logged.
### Data Storage and Collection:
* Tracked using Firebase Analytics events.

* User sessions can be tied to uid in the users collection for deeper analysis.

## Task Success
Measures how effectively users complete core goals in the app.
### Key Metric:
* Goal Completion (Workouts Finished):
The number of workouts successfully completed by a user.


### Data Storage and Collection:

* Each workout document (in workout collection) is created or updated when a user finishes a session.

* Completion is logged as a custom event (workout_completed) and used to calculate success rates and completion averages.

