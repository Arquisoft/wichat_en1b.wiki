# WIChat Database Schema Documentation

## Key Specifications

- **Primary Keys:** All primary key fields (`_id`) use MongoDB's native ObjectId
- **Date Fields:** Dates are stored as BSON Date objects with `default: Date.now`
- **Array Fields:** Used for storing game history and profile visits
- **Document Model:** Uses embedded documents for relationships
- **Validation:** All numeric fields enforce integer validation
- **Unique Constraints:** Username and wikidataId fields are uniquely constrained

---

## Collections and Fields

### User Collection

Stores user accounts and aggregated gameplay statistics.

| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId [pk] | Auto-generated unique identifier |
| `username` | String [unique] | Required unique identifier |
| `email` | String | Optional email address |
| `passwordHash` | String | Required hashed password |
| `image` | String | Profile picture URL |
| `registrationDate` | Date | Auto-generated creation timestamp |
| `gamesPlayed` | Integer | Total games played (default: 0) |
| `questionsAnswered` | Integer | Total questions answered (default: 0) |
| `correctAnswers` | Integer | Correct responses (default: 0) |
| `incorrectAnswers` | Integer | Incorrect responses (default: 0) |
| `profileVisits` | Visit[] | Array of visit subdocuments |
| `totalVisits` | Integer | Summed visit count (default: 0) |
| `games` | Game[] | Array of game session subdocuments |

---

### Game Collection

Tracks individual sessions.

| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId [pk] | Auto-generated unique identifier |
| `gameType` | String | Enum: ['classical', 'suddenDeath', 'timeTrial', 'qod', 'custom'] |
| `questionsAnswered` | Integer | Questions attempted (default: 0) |
| `correctAnswers` | Integer | Correct responses (default: 0) |
| `incorrectAnswers` | Integer | Incorrect responses (default: 0) |
| `score` | Integer | Final score (default: 0) |
| `registrationDate` | Date | Session start timestamp |
| `endDate` | Date | Session end timestamp |

---

### Visit Collection

Embedded within User documents, tracks profile visitors.

| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId [pk] | Auto-generated unique identifier |
| `visitorUsername` | String | Required visitor identifier |
| `visitDate` | Date | Auto-generated timestamp |

---

### WikidataItem Collection

Stores Wikidata entities for question generation.

| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId [pk] | Auto-generated identifier |
| `wikidataId` | String [unique] | Required Wikidata identifier |
| `type` | String | Required entity type |
| `label` | String | Required display label |
| `image` | String | Required image URL |
| `isTest` | Boolean | Testing flag (default: false) |

---

### Question Collection

Core quiz questions and answers.

| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId [pk] | Auto-generated identifier |
| `question` | String | Required question text |
| `images` | String[] | Required image URLs |
| `correctOption` | String | Required correct answer |

---

## Database Schema

![Database schema](https://github.com/Arquisoft/wichat_en1b/blob/master/docs/images/databaseSchema.png)

---

## DBML Code (for [dbdiagram.io](https://dbdiagram.io))

```
Table User {
  _id ObjectId [pk]
  username varchar [unique]
  email varchar
  passwordHash varchar
  image varchar
  registrationDate datetime
  gamesPlayed [ref: > Game._id]
  questionsAnswered int
  correctAnswers int
  incorrectAnswers int
  totalVisits int
}

Table Game {
  _id ObjectId [pk]
  gameType varchar
  questionsAnswered int
  correctAnswers int
  incorrectAnswers int
  score int
  registrationDate datetime
  endDate datetime
}

Table Visit {
  _id ObjectId [pk]
  visitorUsername varchar
  visitDate datetime
}

Table WikidataItem {
  _id ObjectId [pk]
  wikidataId varchar [unique]
  type varchar
  label varchar
  image varchar
  isTest boolean
}

Table Question {
  _id ObjectId [pk]
  question varchar
  images varchar[]
  correctOption varchar
}

Enum GameType {
  classical
  suddenDeath
  timeTrial
  qod
  custom
}

Ref: User.profileVisits > Visit
```