# Purpose
Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
## API Endpoints:

**Base URL:**  
`https://api.api-ninjas.com`  

**Endpoint:**  
`/v1/exercises`  

**Full Path:**  
`https://api.api-ninjas.com/v1/exercises`  

**Request Method:**  
`GET`  

**Purpose:**  
This endpoint retrieves a list of exercises based on optional filters like muscle group, difficulty, and type.

**Response Format**
**Body:**  
Returns a list of exercises matching the query in JSON format. Example:
```json
[
  {
    "name": "Barbell Curl",
    "type": "strength",
    "muscle": "biceps",
    "equipment": "barbell",
    "difficulty": "beginner",
    "instructions": "Stand up straight, hold a barbell with both hands..."
  }
]
```

### 2. RapidAPI - ExerciseDB API  
**Base URL:**  
`https://exercisedb.p.rapidapi.com`  

**Endpoint:**  
`/exercises/name/[name]`  

**Full Path:**  
`https://exercisedb.p.rapidapi.com/exercises/name/[name]`  

**Request Method:**  
`GET`  

**Purpose:**  
This endpoint retrieves exercises that match a specific exercise name.
**Response Format**


**Body:**
Returns a list of exercises by name in JSON format. Example:
```json
[
  {
    "id": "0001",
    "name": "push up",
    "bodyPart": "chest",
    "target": "pectorals",
    "equipment": "body weight",
    "gifUrl": "https://example.com/gif/pushup.gif"
  }
]
```


---

### Authentication

**API-Ninjas:**
Requires an API key sent in the X-Api-Key header.

**ExerciseDB (RapidAPI):**
Requires both a X-RapidAPI-Key and a X-RapidAPI-Host header to authenticate requests.





