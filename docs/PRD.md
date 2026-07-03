# PRD: BabChingu — Food Preference Matching Service for Solo Diners

> This is a single source-of-truth document written so that the MVP can be implemented end-to-end from this document alone.
> The coding AI (Cursor) must treat this document as the sole reference for implementation.

---

**Metadata**

| Field | Details |
|-------|---------|
| Project Name | 밥친구 (BabChingu) |
| Tagline | A mobile app that finds people who match your food preferences so you can eat together |
| Device Target | Mobile App (iOS / Android) |
| Device Details (original) | Mobile App |
| IDE Target | Cursor |
| Tech Stack | React Native · Firebase Functions · Firestore |
| Deployment | Firebase App Distribution + Firebase Functions |

---

## 1. Product Overview

### Tagline
> Food preference survey → Automatic matching with someone of similar taste and age → Schedule a meal via chat

### Mission
Help people who dislike eating alone but struggle to find dining companions connect naturally through the common ground of food preferences.

### Differentiators
- Matching on two axes — food category + age group — minimizes awkwardness
- Survey card format immediately after sign-up captures preferences with minimal friction
- Instagram DM / KakaoTalk-style chat UI delivers a familiar conversation experience

### Personas

| # | Name | Occupation / Age | Situation | Core Pain | Expected Benefit |
|---|------|-----------------|-----------|-----------|-----------------|
| P1 | Lee Honbab | Office worker / 28 | Eats alone at a convenience store every lunch | No colleagues to eat with | Casual meals with someone who shares food tastes |
| P2 | Kim Chwihyang | University student / 22 | No acquaintances at the start of a new semester | Hard to initiate conversation with strangers | Food as a natural conversation starter |
| P3 | Park Isa | Freelancer / 35 | Socially isolated due to remote work | Simply has no one to eat with | Build rapport through same-age-group matching |

### Usage Scenarios

**Scenario A — First-time User**
1. Install app → Sign up with email
2. Complete survey cards (5 food preference cards + age input)
3. Tap "Find My Match" ("취향 매칭하기") → View matching results list
4. Tap a profile that looks interesting → Start chatting

**Scenario B — Returning User**
1. Open app → Home screen (matching list + chat list)
2. Continue a previous conversation from the chat list
3. Explore new matches → Open additional chats

---

## 2. Out of Scope

| Item | Reason |
|------|--------|
| Restaurant reservation / payment integration | Exceeds MVP scope |
| Location-based nearby restaurant recommendations | [TBD: Naver Maps integration scope needs confirmation] |
| Group (3+ person) matching | MVP supports 1:1 matching only |
| Social login (Kakao · Google) | MVP supports email login only |
| Advanced report / block features | MVP provides a simple report button only |
| Restaurant review writing | Out of scope |

---

## 3. Target Users

### P1 — Office Worker Wanting to Escape Solo Dining

| Field | Details |
|-------|---------|
| Occupation / Age | Office worker / 25–35 |
| Context | Eats alone for lunch or dinner 3+ times per week |
| Pain | The process of finding someone to eat with is bothersome and awkward |
| Gain | Shared food preferences naturally generate conversation topics |
| Trigger | The moment they open yet another convenience store lunch box alone |

### P2 — University Student Adapting to a New Environment

| Field | Details |
|-------|---------|
| Occupation / Age | University student / 19–24 |
| Context | New semester, transfer, or just started living alone |
| Pain | Afraid to approach strangers first |
| Gain | Shared food interest reduces the burden of starting a first conversation |
| Trigger | Eating alone in the cafeteria while envying the group at the next table |

### P3 — Freelancer in Need of Social Connection

| Field | Details |
|-------|---------|
| Occupation / Age | Freelancer / remote worker / 30–40 |
| Context | Works from home all day without seeing anyone |
| Pain | Having no one to eat with deepens the sense of isolation |
| Gain | Same-age-group matching enables conversations with genuine common ground |
| Trigger | Feeling lonely while ordering a solo delivery lunch |

---

## 4. Features

| id | Name | Priority | One-line Description | Core User Story | Acceptance Criteria | Screen Ref |
|----|------|----------|---------------------|-----------------|---------------------|------------|
| F-01 | Food Preference Survey | MUST | Select 5+ food preferences via card format immediately after sign-up | I want to enter my food preferences quickly so I can find compatible people | Completing all 5 survey steps saves preference data and navigates to Home | /survey |
| F-02 | Age Collection & Age-Group Matching | MUST | Collect age during the survey and prioritize matches within ±5 years | I want to eat with someone around my age | After entering age, matching results are displayed with the age-group filter applied | /survey |
| F-03 | Preference-Based User Matching | MUST | Display a list of other users sorted by the number of overlapping food preferences | I want to see a list of people whose food tastes are similar to mine | The matching list shows the number of common preferences and the other user's nickname | /matching |
| F-04 | 1:1 Chat | MUST | Real-time messaging in an Instagram DM / KakaoTalk style | I want to chat with my match right away to arrange a meal | A sent message appears on the recipient's screen within 1 second | /chat/:room_id |
| F-05 | Chat List | MUST | List of active chat rooms with last-message preview | I want to see all the people I'm currently talking to at a glance | The chat list screen shows room list, last message, and timestamp | /chat |
| F-06 | Sign Up / Log In | MUST | Create an account and log in with email + password | I want my information stored securely so I can use the app again later | After sign-up, the user is automatically logged in and navigated to the survey screen | /signup, /login |
| F-07 | Edit My Profile | SHOULD | Edit nickname, preferences, and age | I want to update my information when my tastes change | After saving edits, matching results are updated immediately | /profile/edit |

### Detailed Behavior

**F-01 Food Preference Survey**
- One card = one food category (10 categories provided: Korean, Chinese, Japanese, Western, Bunsik, Vegetarian, etc.)
- User selects Like / Dislike by swiping the card left/right or tapping buttons
- At least 3 selections required to proceed to the next step
- Selections are saved to the `food_preference` store immediately
- Upon survey completion, a 100% progress indicator is shown, then the app automatically navigates to the Home screen

**F-02 Age Collection & Age-Group Matching**
- Age (numeric) is entered in the final survey step (validated for range 10–99)
- Age is stored in the `age` field of the `user` store
- Matching sorts ±5-year range as first priority, all users as second priority
- If age is not entered, matching is based on preferences only with no age-group filter

**F-03 Preference-Based User Matching**
- Sorted in descending order by number of common preferences
- Users already in an active chat are shown with a "Chatting" ("대화 중") badge at the top of the list
- A refresh button is provided for the matching list
- Match profile card displays: nickname, number of common preferences, age group
- Tapping a profile card creates a new chat room or navigates to the existing one

**F-04 1:1 Chat**
- Messages received instantly via Firestore real-time listener
- Text messages only (MVP)
- `sent_at` timestamp recorded automatically on message send
- Chat room header displays the other user's nickname and common preferences
- Read receipt indicator (simple boolean)

**F-05 Chat List**
- Sorted in descending order by last message time
- Unread message count badge displayed
- Long-press on a chat room → Leave option

**F-06 Sign Up / Log In**
- Email format validation
- Password minimum 8 characters
- After sign-up, automatically navigates to the survey screen
- On login failure: display "Your email or password is incorrect." ("이메일 또는 비밀번호가 올바르지 않습니다")

**F-07 Edit My Profile**
- Nickname duplicate check
- Re-take Survey button (navigates to the F-01 survey screen)
- Age editable
- Matching list automatically refreshed after saving

---

## 5. Screens & Routes

| Route | Screen Name | Purpose | Entry Point | Key Components | Related Features |
|-------|-------------|---------|-------------|----------------|-----------------|
| `/signup` | Sign Up | Create an account with email + password | First app launch or "Sign Up" ("가입하기") on the login screen | Email input, password input, sign-up button | F-06 |
| `/login` | Log In | Log in with an existing account | First app launch | Email input, password input, login button | F-06 |
| `/survey` | Food Preference Survey | Select preference cards + enter age (step-by-step wizard) | Automatically after sign-up | Survey cards, progress bar, Like/Dislike buttons, age input field | F-01, F-02 |
| `/home` | Home (Matching List) | Display list of users with matching food preferences | After survey completion or bottom tab "Matching" ("매칭") | Match card list, refresh button, common preference badge | F-03 |
| `/chat` | Chat List | List of active chat rooms | Bottom tab "Chat" ("채팅") | Chat room card list, last message preview, unread count badge | F-05 |
| `/chat/:room_id` | Chat Room | 1:1 real-time chat | Tap a match card or chat list item | Message bubbles, text input field, send button, partner nickname header | F-04 |
| `/profile/edit` | Edit Profile | Edit nickname, age, and preferences | Profile icon in the top-right corner of Home | Nickname input, age input, re-take survey button, save button | F-07 |

### Screen Flow

```
First App Launch
  └─ Not logged in → /login
       ├─ Tap "Sign Up" → /signup → Sign-up complete → /survey
       └─ Login success → /home (if survey completed) or /survey (if survey not completed)

/survey (step-by-step wizard)
  ├─ Steps 1–5: Like / Dislike food cards
  ├─ Step 6: Enter age
  └─ Complete → /home

/home (bottom tabs: Matching | Chat)
  ├─ Tap match card → /chat/:room_id (create new chat room or enter existing one)
  ├─ Bottom tab "Chat" → /chat
  └─ Top-right profile icon → /profile/edit

/chat
  └─ Tap chat room card → /chat/:room_id

/profile/edit
  └─ "Re-take Survey" ("취향 재설문") button → /survey
```

---

## 6. Data Model

> Written based on Firestore collections. Each document's unique identifier uses a Firestore auto-generated ID.

### Entity Relationship Summary

```
User (1) ──── (N) FoodPreference
User (1) ──── (N) MatchResult
User (1) ──── (N) ChatRoom  [through ChatRoomMember]
ChatRoom (1) ── (N) Message
```

---

### User

| Field | Type | PK/FK | Required | Default | Description |
|-------|------|-------|----------|---------|-------------|
| id | string | PK | ✓ | Firebase Auth UID | Unique user identifier |
| email | string | UNIQUE | ✓ | — | Login email |
| nickname | string | UNIQUE | ✓ | — | Display name |
| age | number | — | ✗ | null | Age (10–99) |
| age_group | string | — | ✗ | null | Age group label (e.g., "20s") |
| survey_completed | boolean | — | ✓ | false | Whether the survey has been completed |
| created_at | timestamp | — | ✓ | Server time | Account creation time |
| updated_at | timestamp | — | ✓ | Server time | Last modification time |

- Index: `age_group` (for matching filter)
- Constraint: `nickname` 1–12 characters, no special characters

---

### FoodPreference

| Field | Type | PK/FK | Required | Default | Description |
|-------|------|-------|----------|---------|-------------|
| id | string | PK | ✓ | Auto-generated | Unique preference record identifier |
| user_id | string | FK → User.id | ✓ | — | User who owns this preference |
| food_category | string | — | ✓ | — | Food category (e.g., "Korean", "Japanese") |
| liked | boolean | — | ✓ | — | true = Like / false = Dislike |
| created_at | timestamp | — | ✓ | Server time | Time of selection |

- Index: `user_id` (for per-user preference lookup), `food_category + liked` (for matching calculation)
- Constraint: `(user_id, food_category)` composite UNIQUE — duplicate entries for the same category are not allowed

---

### MatchResult

| Field | Type | PK/FK | Required | Default | Description |
|-------|------|-------|----------|---------|-------------|
| id | string | PK | ✓ | Auto-generated | Unique match record identifier |
| requester_id | string | FK → User.id | ✓ | — | User who requested the match |
| target_id | string | FK → User.id | ✓ | — | Target user of the match |
| common_count | number | — | ✓ | 0 | Number of common preferences |
| age_diff | number | — | ✓ | 0 | Age difference (absolute value) |
| status | string | — | ✓ | "pending" | pending / accepted / rejected |
| created_at | timestamp | — | ✓ | Server time | Match creation time |

- Index: `requester_id + common_count` (for list sorting)
- Constraint: `(requester_id, target_id)` composite UNIQUE

---

### ChatRoom

| Field | Type | PK/FK | Required | Default | Description |
|-------|------|-------|----------|---------|-------------|
| id | string | PK | ✓ | Auto-generated | Unique chat room identifier |
| member_ids | string[] | FK → User.id[] | ✓ | — | Array of participating user IDs (2 members) |
| last_message | string | — | ✗ | null | Last message content preview |
| last_message_at | timestamp | — | ✗ | null | Time of last message |
| created_at | timestamp | — | ✓ | Server time | Chat room creation time |

- Index: `member_ids` (for array-contains queries)
- Constraint: `member_ids` array length = 2

---

### Message

| Field | Type | PK/FK | Required | Default | Description |
|-------|------|-------|----------|---------|-------------|
| id | string | PK | ✓ | Auto-generated | Unique message identifier |
| room_id | string | FK → ChatRoom.id | ✓ | — | Chat room this message belongs to |
| sender_id | string | FK → User.id | ✓ | — | User who sent the message |
| content | string | — | ✓ | — | Message content (max 500 characters) |
| is_read | boolean | — | ✓ | false | Whether the recipient has read the message |
| sent_at | timestamp | — | ✓ | Server time | Time of sending |

- Index: `room_id + sent_at` (for chronological message retrieval)
- Constraint: `content` max 500 characters

---

## 7. Backend Contract

> Firebase Functions-based. All authenticated requests require the `Authorization: Bearer {Firebase ID Token}` header.

| Method | Path | Request Body | Success Response (200) | Error Codes | Auth Scope | Calling Screen |
|--------|------|-------------|----------------------|-------------|------------|----------------|
| POST | `/auth/signup` | `{email, password, nickname}` | `{uid, created_at}` | 400 (format error), 409 (email duplicate) | Unauthenticated | /signup |
| POST | `/auth/login` | `{email, password}` | `{token, uid}` | 401 (auth failure) | Unauthenticated | /login |
| GET | `/auth/me` | — | `{uid, email, nickname, age, survey_completed}` | 401 | Login required | /home, /profile/edit |
| POST | `/survey/submit` | `{preferences: [{food_category, liked}], age}` | `{survey_completed: true}` | 400 (fewer than 3 selections), 401 | Login required | /survey |
| GET | `/matching/list` | query: `?limit=20&offset=0` | `[{target_id, nickname, common_count, age_diff, age_group}]` | 401, 404 (survey not completed) | Login required | /home |
| POST | `/matching/start` | `{target_id}` | `{room_id}` | 400, 401, 409 (chat room already exists) | Login required | /home |
| GET | `/chat/rooms` | — | `[{room_id, partner_nickname, last_message, last_message_at, unread_count}]` | 401 | Login required | /chat |
| GET | `/chat/rooms/:room_id/messages` | query: `?limit=50&before=<timestamp>`