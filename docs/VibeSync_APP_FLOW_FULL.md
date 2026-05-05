# 📄 APP_FLOW.md --- **VibeSync Application Flow Documentation**

------------------------------------------------------------------------

# 1. 🚪 Entry Points

Users can enter VibeSync through:

1.  **Direct URL (Homepage)**
    -   `/`
    -   Default landing page
2.  **Returning User (Session Active)**
    -   Auto-redirect to `/app`
3.  **Shared Link (Future Scope, fallback to homepage)**
    -   Redirect to `/`
4.  **Authentication Redirect**
    -   After Google login → `/onboarding` (first-time)
    -   Returning user → `/app`

------------------------------------------------------------------------

# 2. 🔄 Core User Flows

------------------------------------------------------------------------

# 🔵 FLOW 1 --- Onboarding / Registration

------------------------------------------------------------------------

## ✅ Happy Path

**Step 1 --- Landing Page (`/`)**\
- Elements: - Hero animation - "Login with Google" button - "Sign up"
button

➡ User clicks **Login with Google**

➡ System: - Opens OAuth popup - Authenticates user

➡ If new user: - Redirect → `/onboarding`

➡ If existing user: - Redirect → `/app`

------------------------------------------------------------------------

**Step 2 --- Onboarding (`/onboarding`)**

Elements: - Select favorite artists (multi-select) - Select genres
(checkboxes) - Select mood preferences - "Continue" button

➡ User selects preferences\
➡ Clicks "Continue"

➡ System: - Validates minimum selections (≥3 artists, ≥1 genre) - Saves
to DB

➡ Redirect → `/app`

------------------------------------------------------------------------

## ❌ Error States

  Scenario        Behavior
  --------------- ------------------------------------------------
  OAuth fails     Show: "Login failed. Please try again."
  No selections   Show: "Select at least 3 artists and 1 genre."
  Network error   Show retry button

------------------------------------------------------------------------

## ⚠️ Edge Cases

-   User closes onboarding → redirect back on next login\
-   User refreshes → resume onboarding\
-   Session expires → redirect `/`

------------------------------------------------------------------------

# 🔵 FLOW 2 --- Main Feature Usage (Playlist Generation)

------------------------------------------------------------------------

## ✅ Happy Path

**Step 1 --- Dashboard (`/app`)**

Elements: - Search bar - Mood input field - "Use Weather" button -
Location selector - Generate Playlist button

------------------------------------------------------------------------

➡ User enters mood: \> "late night focus"

➡ Clicks **Generate**

------------------------------------------------------------------------

➡ System: 1. Parses mood 2. Fetches songs 3. Applies ranking 4. Displays
playlist

➡ UI updates: - Playlist panel populated - First song auto-loaded

------------------------------------------------------------------------

➡ User clicks **Play**

➡ System: - Loads YouTube player - Starts playback

------------------------------------------------------------------------

## ❌ Error States

  -----------------------------------------------------------------------
  Scenario                            Behavior
  ----------------------------------- -----------------------------------
  Empty mood input                    "Please enter your mood"

  No songs found                      "No matching songs found. Showing
                                      fallback playlist."

  API timeout (\>5s)                  "Taking longer than expected.
                                      Retry?"

  YouTube video unavailable           Skip to next track
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## ⚠️ Edge Cases

-   User changes mood mid-generation → cancel previous request\
-   User refreshes → reload last playlist\
-   Playlist \<10 songs → auto-fetch more

------------------------------------------------------------------------

# 🔵 FLOW 3 --- Weather-Based Playlist

------------------------------------------------------------------------

## ✅ Happy Path

➡ User clicks **Use Weather**

➡ System: 1. Requests location permission 2. Fetches weather 3. Maps
weather → mood 4. Generates playlist

➡ Playlist displayed

------------------------------------------------------------------------

## ❌ Error States

  Scenario           Behavior
  ------------------ ------------------------------------------------
  Location denied    "Enable location or select manually"
  Weather API fail   "Unable to fetch weather. Using default vibe."

------------------------------------------------------------------------

## ⚠️ Edge Cases

-   Slow GPS response → loading spinner\
-   Invalid coordinates → fallback mood

------------------------------------------------------------------------

# 🔵 FLOW 4 --- Location-Based Playlist

------------------------------------------------------------------------

## ✅ Happy Path

➡ User selects "Gym" location

➡ System: - Retrieves saved coordinates - Maps to playlist type -
Generates playlist

➡ Playlist displayed

------------------------------------------------------------------------

➡ User clicks **Save Playlist**

➡ Stored in DB

------------------------------------------------------------------------

## ❌ Error States

  Scenario                Behavior
  ----------------------- ----------------------------------
  No saved locations      "Add a location first"
  Invalid location data   "Location error. Please update."

------------------------------------------------------------------------

## ⚠️ Edge Cases

-   Duplicate location names → prompt rename\
-   Deleted location used → fallback

------------------------------------------------------------------------

# 🔵 FLOW 5 --- Account Management

------------------------------------------------------------------------

## ✅ Happy Path

➡ User clicks profile icon

Options: - View profile - Logout

➡ Click logout

➡ System: - Clears session - Redirects → `/`

------------------------------------------------------------------------

## ❌ Error States

  Scenario       Behavior
  -------------- ------------------------------------
  Logout fails   "Something went wrong. Try again."

------------------------------------------------------------------------

## ⚠️ Edge Cases

-   Session expiry → auto logout\
-   Multiple tabs → sync logout

------------------------------------------------------------------------

# 🔵 FLOW 6 --- Lyrics Display

------------------------------------------------------------------------

## ✅ Happy Path

➡ Song playing

➡ User clicks **Lyrics**

➡ System: - Fetches lyrics - Syncs with timestamp

➡ Displays scrolling lyrics

------------------------------------------------------------------------

## ❌ Error States

  Scenario              Behavior
  --------------------- ------------------------
  No lyrics available   "Lyrics not available"
  Sync failure          Show static lyrics

------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. 🗺️ Navigation Map

    /
     ├── /login (optional)
     ├── /onboarding
     └── /app
          ├── /player
          ├── /saved
          ├── /profile

------------------------------------------------------------------------

# 4. 📱 Screen Inventory

------------------------------------------------------------------------

## 🔹 Landing Page (`/`)

-   Access: Public
-   Purpose: Entry + engagement

Elements: - Hero animation - Login buttons

States: - Loading - Error (auth fail)

------------------------------------------------------------------------

## 🔹 Onboarding (`/onboarding`)

-   Access: Authenticated (new users)

Elements: - Artist selection - Genre selection

States: - Empty - Validation error

------------------------------------------------------------------------

## 🔹 Dashboard (`/app`)

-   Access: Authenticated

Elements: - Mood input - Weather button - Playlist panel

States: - Loading playlist - Empty playlist - Error

------------------------------------------------------------------------

## 🔹 Player

-   Embedded YouTube player
-   Controls

States: - Buffering - Playing - Error

------------------------------------------------------------------------

## 🔹 Profile

-   User data
-   Logout

------------------------------------------------------------------------

------------------------------------------------------------------------

# 5. ⚖️ Decision Points

------------------------------------------------------------------------

### Mood Input

    IF input length < 3
    THEN show error
    ELSE proceed

------------------------------------------------------------------------

### Weather Flow

    IF location permission denied
    THEN manual selection
    ELSE fetch weather

------------------------------------------------------------------------

### Playlist Generation

    IF songs < 10
    THEN fetch more
    ELSE display

------------------------------------------------------------------------

### Onboarding

    IF selections < minimum
    THEN block progression

------------------------------------------------------------------------

# 6. 🚨 Error Handling

------------------------------------------------------------------------

## 404

-   Message: "Page not found"
-   Action: "Go Home"

------------------------------------------------------------------------

## 500

-   Message: "Something went wrong"
-   Action: Retry button

------------------------------------------------------------------------

## Offline

-   Message: "You are offline"
-   Disable:
    -   playlist generation
-   Allow:
    -   saved playlists

------------------------------------------------------------------------

# 7. 📱 Responsive Behavior

------------------------------------------------------------------------

## Desktop

-   Full layout:
    -   left: playlist
    -   center: player
    -   right: controls

------------------------------------------------------------------------

## Mobile

-   Single column:
    -   player first
    -   swipe for playlist
-   Reduce animations

------------------------------------------------------------------------

## Differences

  Feature          Desktop       Mobile
  ---------------- ------------- -----------
  Hero animation   Full video    Optimized
  Player layout    Multi-panel   Stacked
  Interaction      Hover         Tap

------------------------------------------------------------------------

# 🧠 FINAL NOTE

This app flow ensures: - Every action → clear outcome\
- Every error → handled\
- Every edge case → covered
