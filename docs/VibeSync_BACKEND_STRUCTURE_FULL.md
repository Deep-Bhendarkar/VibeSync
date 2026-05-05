# 📄 BACKEND_STRUCTURE.md --- **VibeSync Backend Architecture**

------------------------------------------------------------------------

# 1. 🧠 Architecture Overview

## 🏗️ Architecture Pattern

-   **Type:** Monolithic modular backend (Node.js + Express)
-   **Pattern:** Layered Architecture
    -   Controller → Service → Repository → Database

------------------------------------------------------------------------

## 🔐 Authentication Strategy

-   **Primary:** JWT-based authentication
-   **OAuth:** Google Authentication (via Supabase/Auth service)
-   **Session Management:** Refresh tokens stored in DB

------------------------------------------------------------------------

## 🔄 Data Flow

1.  User sends request (Frontend → API)
2.  Auth middleware validates JWT
3.  Controller handles request
4.  Service processes logic
5.  Repository interacts with DB
6.  Response returned

------------------------------------------------------------------------

## ⚡ Caching Strategy (High-Level)

-   Redis caching for:
    -   Generated playlists
    -   Weather responses
-   Cache invalidation on:
    -   user preference update
    -   new playlist generation

------------------------------------------------------------------------

# 2. 🗄️ Database Schema (PostgreSQL)

------------------------------------------------------------------------

## 🧑 USERS

  Column          Type           Constraints        Description
  --------------- -------------- ------------------ -----------------
  id              UUID           PK                 User ID
  email           VARCHAR(255)   UNIQUE, NOT NULL   Email
  password_hash   VARCHAR(255)   NULL               Password
  google_id       VARCHAR(255)   UNIQUE             Google OAuth ID
  name            VARCHAR(100)   NOT NULL           User name
  created_at      TIMESTAMP      DEFAULT NOW()      Created
  updated_at      TIMESTAMP      DEFAULT NOW()      Updated

Indexes: - PK(id) - UNIQUE(email) - UNIQUE(google_id)

------------------------------------------------------------------------

## 🔐 SESSIONS

  Column          Type           Constraints                        Description
  --------------- -------------- ---------------------------------- -------------
  id              UUID           PK                                 Session ID
  user_id         UUID           FK → users(id) ON DELETE CASCADE   User
  refresh_token   VARCHAR(500)   NOT NULL                           Token
  expires_at      TIMESTAMP      NOT NULL                           Expiry
  created_at      TIMESTAMP      DEFAULT NOW()                      Created
  updated_at      TIMESTAMP      DEFAULT NOW()                      Updated

------------------------------------------------------------------------

## 📍 LOCATIONS

  Column       Type           Constraints
  ------------ -------------- ---------------
  id           UUID           PK
  user_id      UUID           FK CASCADE
  name         VARCHAR(100)   NOT NULL
  latitude     DECIMAL(9,6)   NOT NULL
  longitude    DECIMAL(9,6)   NOT NULL
  created_at   TIMESTAMP      DEFAULT NOW()
  updated_at   TIMESTAMP      DEFAULT NOW()

------------------------------------------------------------------------

## 🎧 SONGS

  Column       Type           Constraints
  ------------ -------------- ---------------
  id           UUID           PK
  youtube_id   VARCHAR(50)    UNIQUE
  title        VARCHAR(255)   NOT NULL
  thumbnail    TEXT           
  created_at   TIMESTAMP      DEFAULT NOW()
  updated_at   TIMESTAMP      DEFAULT NOW()

------------------------------------------------------------------------

## ❤️ USER_LIKES

  Column       Type        Constraints
  ------------ ----------- ---------------
  id           UUID        PK
  user_id      UUID        FK CASCADE
  song_id      UUID        FK CASCADE
  created_at   TIMESTAMP   DEFAULT NOW()
  updated_at   TIMESTAMP   DEFAULT NOW()

------------------------------------------------------------------------

## 📜 PLAY_HISTORY

  Column       Type        Constraints
  ------------ ----------- ---------------
  id           UUID        PK
  user_id      UUID        FK CASCADE
  song_id      UUID        FK CASCADE
  played_at    TIMESTAMP   DEFAULT NOW()
  created_at   TIMESTAMP   DEFAULT NOW()
  updated_at   TIMESTAMP   DEFAULT NOW()

------------------------------------------------------------------------

## 🎼 PLAYLISTS

  Column        Type           Constraints
  ------------- -------------- ---------------
  id            UUID           PK
  user_id       UUID           FK CASCADE
  name          VARCHAR(100)   
  mood          VARCHAR(100)   
  weather       VARCHAR(100)   
  location_id   UUID           FK
  created_at    TIMESTAMP      DEFAULT NOW()
  updated_at    TIMESTAMP      DEFAULT NOW()

------------------------------------------------------------------------

## 🎵 PLAYLIST_SONGS

  Column        Type        Constraints
  ------------- ----------- ---------------
  id            UUID        PK
  playlist_id   UUID        FK CASCADE
  song_id       UUID        FK CASCADE
  order_index   INT         
  created_at    TIMESTAMP   DEFAULT NOW()
  updated_at    TIMESTAMP   DEFAULT NOW()

------------------------------------------------------------------------

## 🧠 USER_PREFERENCES

  Column         Type          Constraints
  -------------- ------------- ---------------
  id             UUID          PK
  user_id        UUID          FK CASCADE
  genres         TEXT          
  artists        TEXT          
  energy_level   VARCHAR(50)   
  created_at     TIMESTAMP     DEFAULT NOW()
  updated_at     TIMESTAMP     DEFAULT NOW()

------------------------------------------------------------------------

# Relationships

-   users → playlists (1:N)
-   playlists → songs (M:N)
-   users → locations (1:N)
-   users → likes (1:N)

------------------------------------------------------------------------

# 3. 🔌 API ENDPOINTS

------------------------------------------------------------------------

## 🔐 AUTH

### POST /auth/register

Request:

``` json
{
  "email": "test@mail.com",
  "password": "12345678",
  "name": "User"
}
```

Validation: - email valid format - password ≥8 chars

Response:

``` json
{
  "message": "User created"
}
```

Errors: - 400: invalid input - 409: email exists

------------------------------------------------------------------------

### POST /auth/login

Response:

``` json
{
  "accessToken": "...",
  "refreshToken": "..."
}
```

Errors: - 401 invalid credentials

------------------------------------------------------------------------

------------------------------------------------------------------------

## 🎧 PLAYLIST

### POST /playlist/generate

Auth: Required

Request:

``` json
{
  "mood": "focus",
  "weather": "rain",
  "locationId": "uuid"
}
```

Response:

``` json
{
  "songs": []
}
```

Errors: - 400 invalid input - 500 generation error

------------------------------------------------------------------------

------------------------------------------------------------------------

## 📍 LOCATION

### POST /location

``` json
{
  "name": "Gym",
  "latitude": 19.0760,
  "longitude": 72.8777
}
```

------------------------------------------------------------------------

## ❤️ LIKE SONG

POST /songs/:id/like

------------------------------------------------------------------------

## 📜 HISTORY

GET /history

------------------------------------------------------------------------

# 4. 🔐 Authentication Details

## JWT Payload

``` json
{
  "userId": "uuid",
  "email": "user@mail.com"
}
```

-   Access Token: 15 min\
-   Refresh Token: 7 days

------------------------------------------------------------------------

## Authorization Levels

-   Public
-   Authenticated

------------------------------------------------------------------------

## Password Hashing

-   bcrypt rounds: 12

------------------------------------------------------------------------

# 5. 🚨 Error Format

``` json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Invalid data"
  }
}
```

------------------------------------------------------------------------

# 6. ⚡ Caching Strategy

  Data       TTL
  ---------- --------
  playlist   10 min
  weather    5 min

Key format:

    playlist:{userId}:{mood}:{weather}

------------------------------------------------------------------------

# 7. 🚦 Rate Limiting

-   Auth: 5 req/min
-   Playlist: 20 req/min
-   General: 60 req/min

------------------------------------------------------------------------

# 8. 🔄 Migration Strategy

-   Tool: Prisma Migrate\
-   Process:
    1.  Create migration
    2.  Review
    3.  Apply

Rollback: - revert migration file

------------------------------------------------------------------------

# 🧠 FINAL NOTE

This backend is: - scalable\
- secure\
- production-ready
