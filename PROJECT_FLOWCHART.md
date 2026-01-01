# JobGenie: Project Flowcharts
## Visual Representation of System Flows

---

## 1. Overall System Flow

```
                    ┌─────────────────────┐
                    │   START: User Opens │
                    │      Application    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Welcome Screen     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Is User Logged In? │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │   Login Screen    │      │  Main Screen     │
         │   Signup Screen   │      │  (Dashboard)     │
         └────────┬──────────┘      └────────┬─────────┘
                  │                           │
                  └───────────┬───────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │  Profile Complete?   │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │ Profile Setup     │      │  Job Listing      │
         │    Screen         │      │     Screen        │
         └────────┬──────────┘      └────────┬──────────┘
                  │                          │
                  └───────────┬──────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │   Main Navigation   │
                    │  (Bottom Nav Bar)   │
                    └──────┬──────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Dashboard   │  │  Job Search  │  │   Profile    │
│   Screen     │  │    Screen    │  │   Screen     │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

## 2. User Authentication Flow

```
                    ┌─────────────────────┐
                    │   Welcome Screen      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Clicks "Get   │
                    │      Started"       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Has Account?       │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │   Login Screen   │      │   Signup Screen  │
         └────────┬──────────┘      └────────┬─────────┘
                  │                           │
                  │                           │
         ┌────────▼──────────┐      ┌────────▼──────────┐
         │ Enter Email &     │      │ Enter Details &   │
         │    Password       │      │   Create Account  │
         └────────┬──────────┘      └────────┬──────────┘
                  │                           │
                  │                           │
         ┌────────▼──────────┐      ┌────────▼──────────┐
         │ Firebase Auth     │      │ Firebase Auth     │
         │  Authentication   │      │   Registration    │
         └────────┬──────────┘      └────────┬──────────┘
                  │                           │
                  └───────────┬───────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │  Authentication     │
                    │     Success?        │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │  Check Profile   │      │  Show Error &     │
         │  Completion in   │      │  Return to Login  │
         │    Firestore     │      └──────────────────┘
         └────────┬──────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ Profile Complete?│
         └──────┬───────────┘
                │
        ┌───────┴───────┐
        │               │
        ▼               ▼
┌──────────────┐  ┌──────────────┐
│ Navigate to  │  │ Navigate to  │
│ Profile Setup│  │  Main Screen │
└──────────────┘  └──────────────┘
```

---

## 3. Job Search and Matching Flow

```
                    ┌─────────────────────┐
                    │   Job Listing        │
                    │      Screen          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Enters Search │
                    │  Criteria (Keywords, │
                    │  Location, Filters) │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Job API Service    │
                    │  (Parallel Calls)  │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Jooble API  │      │  Adzuna API  │      │ Careerjet API│
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                      │
       └─────────────────────┼──────────────────────┘
                             │
                             ▼
                    ┌─────────────────────┐
                    │  Aggregate &         │
                    │  Deduplicate Jobs   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Job Matching       │
                    │     Service         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Calculate Match     │
                    │  Percentage for      │
                    │  Each Job:          │
                    │  - Skills (40%)     │
                    │  - Location (25%)   │
                    │  - Salary (20%)     │
                    │  - Job Type (15%)   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Sort Jobs by Match  │
                    │     Percentage       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Display Jobs with  │
                    │  Match Badges       │
                    │  (Popular & Recent) │
                    └─────────────────────┘
```

---

## 4. Resume Generation Flow (Phase 3)

```
                    ┌─────────────────────┐
                    │   Job Detail        │
                    │      Screen          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Clicks        │
                    │  "Generate Resume" │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Resume Generation  │
                    │      Screen         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Selects       │
                    │  Template (Optional)│
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Click "Generate"   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Show Loading        │
                    │    Indicator         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Resume Generation  │
                    │     Service         │
                    └──────────┬───────────┘
                               │
                               ▼
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Fetch User   │      │  Fetch Job   │      │  AI Service   │
│   Profile    │      │  Description │      │  (OpenAI API) │
│  from        │      │  from Job    │      │               │
│  Firestore   │      │  Object      │      │               │
└──────┬───────┘      └──────┬───────┘      └──────┬────────┘
       │                     │                      │
       └─────────────────────┼──────────────────────┘
                             │
                             ▼
                    ┌─────────────────────┐
                    │  Build AI Prompt:   │
                    │  - Job Description  │
                    │  - User Skills      │
                    │  - User Experience │
                    │  - Job Requirements │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Send to OpenAI     │
                    │  GPT API            │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Receive AI        │
                    │  Generated Content │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Structure Resume   │
                    │  Sections:         │
                    │  - Summary          │
                    │  - Experience       │
                    │  - Skills           │
                    │  - Education        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  PDF Service        │
                    │  Generate PDF       │
                    │  with Selected      │
                    │  Template           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Storage Service    │
                    │  - Save PDF to      │
                    │    Firebase Storage │
                    │  - Save Metadata to │
                    │    Firestore        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Resume Preview     │
                    │      Screen         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Options:      │
                    │  - Download PDF     │
                    │  - Share Resume     │
                    │  - Regenerate       │
                    │  - Apply to Job     │
                    └─────────────────────┘
```

---

## 5. Application Tracking Flow (Phase 4)

```
                    ┌─────────────────────┐
                    │   Job Detail        │
                    │      Screen          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Clicks        │
                    │  "Apply Now"        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Check if Resume    │
                    │  Already Generated │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │  Use Existing    │      │  Generate New    │
         │     Resume       │      │     Resume       │
         └────────┬──────────┘      └────────┬─────────┘
                  │                           │
                  └───────────┬───────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │  Application        │
                    │     Service        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Create Application │
                    │  Record in Firestore│
                    │  with Status:       │
                    │  - Applied          │
                    │  - Resume ID        │
                    │  - Job ID           │
                    │  - Date Applied     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Show Success       │
                    │    Message          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Application        │
                    │  History Screen     │
                    │  (View All          │
                    │   Applications)     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Can Track:    │
                    │  - Application      │
                    │    Status           │
                    │  - View Resume      │
                    │  - Update Status    │
                    │  - View Analytics   │
                    └─────────────────────┘
```

---

## 6. Profile Management Flow

```
                    ┌─────────────────────┐
                    │   Profile Screen    │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Load Profile Data  │
                    │  from Firestore    │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Display Profile    │
                    │  Information:       │
                    │  - Personal Info    │
                    │  - Skills           │
                    │  - Experience       │
                    │  - Salary           │
                    │  - Avatar           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  User Actions:      │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │  Edit Profile    │      │  Upload Avatar   │
         │  Information     │      │  (Image Picker)  │
         └────────┬──────────┘      └────────┬─────────┘
                  │                           │
                  │                           ▼
                  │                  ┌──────────────────┐
                  │                  │  Upload to       │
                  │                  │  Firebase Storage│
                  │                  └────────┬─────────┘
                  │                           │
                  │                           ▼
                  │                  ┌──────────────────┐
                  │                  │  Get Download URL│
                  │                  └────────┬─────────┘
                  │                           │
                  └───────────┬───────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │  User Clicks        │
                    │  "Save Profile"     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Validate Form      │
                    │  Data               │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │  Validation      │      │  Show Error     │
         │  Success         │      │  Messages       │
         └────────┬──────────┘      └──────────────────┘
                  │
                  ▼
         ┌──────────────────┐
         │  Save to         │
         │  Firestore &     │
         │  SharedPreferences│
         └────────┬──────────┘
                  │
                  ▼
         ┌──────────────────┐
         │  Update Profile  │
         │  Strength        │
         │  Indicator       │
         └────────┬──────────┘
                  │
                  ▼
         ┌──────────────────┐
         │  Show Success    │
         │  Message         │
         └──────────────────┘
```

---

## 7. System Architecture Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                              │
│              (Flutter Mobile Application)                    │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   UI Screens │  │   Widgets    │  │  Navigation  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                 APPLICATION LAYER                            │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Services   │  │   Models     │  │  Utilities   │      │
│  │              │  │              │  │              │      │
│  │ - Auth       │  │ - Job        │  │ - Prompts    │      │
│  │ - Job API    │  │ - Resume     │  │ - Validators │      │
│  │ - Matching   │  │ - User       │  │ - Helpers    │      │
│  │ - AI         │  │              │  │              │      │
│  │ - Resume Gen │  │              │  │              │      │
│  │ - PDF        │  │              │  │              │      │
│  │ - Storage    │  │              │  │              │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              EXTERNAL SERVICES LAYER                         │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Job APIs    │  │  OpenAI API  │  │  Firebase    │      │
│  │              │  │              │  │              │      │
│  │ - Jooble     │  │ - GPT-3.5    │  │ - Auth       │      │
│  │ - Adzuna     │  │ - GPT-4      │  │ - Firestore  │      │
│  │ - Careerjet  │  │              │  │ - Storage    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Data Flow Diagram

```
                    ┌─────────────────────┐
                    │   User Input        │
                    │  (Search, Profile)   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Application Layer   │
                    │  (Services)          │
                    └──────────┬───────────┘
                               │
                               ▼
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  External    │      │  AI Service  │      │  Firebase    │
│  Job APIs    │      │  (OpenAI)    │      │  Services     │
│              │      │              │      │              │
│  Returns:    │      │  Returns:    │      │  Stores:     │
│  - Job List  │      │  - Resume    │      │  - User Data │
│  - Job Details│     │    Content   │      │  - Resumes   │
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                      │
       └─────────────────────┼──────────────────────┘
                             │
                             ▼
                    ┌─────────────────────┐
                    │  Process &          │
                    │  Transform Data     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Local Storage      │
                    │  (Cache)            │
                    │  SharedPreferences  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Update UI          │
                    │  (Display Results)   │
                    └─────────────────────┘
```

---

## 9. Error Handling Flow

```
                    ┌─────────────────────┐
                    │  API Call /         │
                    │  Operation          │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Operation          │
                    │  Success?           │
                    └──────┬───────────┬──┘
                           │           │
                    ┌──────┘           └──────┐
                    │                          │
                    ▼                          ▼
         ┌──────────────────┐      ┌──────────────────┐
         │  Return Success  │      │  Catch Exception │
         │  Data            │      │                  │
         └──────────────────┘      └────────┬─────────┘
                                            │
                                            ▼
                    ┌─────────────────────┐
                    │  Identify Error     │
                    │  Type:              │
                    │  - Network Error    │
                    │  - API Error        │
                    │  - Auth Error       │
                    │  - Validation Error │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Handle Error:      │
                    │  - Retry Logic      │
                    │  - Fallback Data    │
                    │  - User Notification│
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  Show Error Message │
                    │  to User            │
                    └─────────────────────┘
```

---

## 10. Complete User Journey Flow

```
START
  │
  ▼
┌─────────────────┐
│ Welcome Screen  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Login/Signup   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Profile Setup   │
│ (First Time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Main Screen     │
│ (Dashboard)     │
└────────┬────────┘
         │
         ├─────────────────┬─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Dashboard   │  │  Job Search  │  │   Profile    │
│  Screen      │  │  Screen       │  │   Screen     │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       │                  │                  │
       │                  ▼                  │
       │         ┌─────────────────┐         │
       │         │  Search Jobs    │         │
       │         │  Apply Filters  │         │
       │         └────────┬────────┘         │
       │                  │                  │
       │                  ▼                  │
       │         ┌─────────────────┐         │
       │         │  View Job       │         │
       │         │  Details        │         │
       │         └────────┬────────┘         │
       │                  │                  │
       │                  ▼                  │
       │         ┌─────────────────┐         │
       │         │ Generate Resume │         │
       │         │ (Phase 3)       │         │
       │         └────────┬────────┘         │
       │                  │                  │
       │                  ▼                  │
       │         ┌─────────────────┐         │
       │         │ Preview Resume  │         │
       │         └────────┬────────┘         │
       │                  │                  │
       │                  ▼                  │
       │         ┌─────────────────┐         │
       │         │ Apply to Job    │         │
       │         │ (Phase 4)       │         │
       │         └────────┬────────┘         │
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Track           │
                 │ Applications    │
                 │ (Phase 4)       │
                 └─────────────────┘
```

---

## 11. Mermaid Diagram Format (For Documentation)

```mermaid
graph TD
    A[Start: User Opens App] --> B[Welcome Screen]
    B --> C{User Logged In?}
    C -->|No| D[Login/Signup]
    C -->|Yes| E[Main Screen]
    D --> F[Firebase Auth]
    F --> G{Profile Complete?}
    G -->|No| H[Profile Setup]
    G -->|Yes| E
    H --> E
    E --> I[Dashboard]
    E --> J[Job Search]
    E --> K[Profile]
    J --> L[Search & Filter]
    L --> M[Job APIs]
    M --> N[Job Matching]
    N --> O[Display Jobs]
    O --> P[Job Details]
    P --> Q[Generate Resume]
    Q --> R[AI Service]
    R --> S[PDF Generation]
    S --> T[Resume Preview]
    T --> U[Apply to Job]
    U --> V[Application Tracking]
```

---

## 12. Module Interaction Flow

```
┌─────────────────┐
│  UI Layer       │
│  (Screens)      │
└────────┬────────┘
         │
         │ Calls
         ▼
┌─────────────────┐
│ Service Layer   │
│                 │
│ ┌─────────────┐ │
│ │ Auth Service│ │
│ └──────┬──────┘ │
│        │        │
│ ┌──────▼──────┐ │
│ │ Job API     │ │──┐
│ │ Service     │ │  │
│ └──────┬──────┘ │  │
│        │        │  │
│ ┌──────▼──────┐ │  │
│ │ Matching    │ │  │
│ │ Service     │ │  │
│ └──────┬──────┘ │  │
│        │        │  │
│ ┌──────▼──────┐ │  │
│ │ AI Service  │ │  │
│ └──────┬──────┘ │  │
│        │        │  │
│ ┌──────▼──────┐ │  │
│ │ Resume Gen  │ │  │
│ │ Service     │ │  │
│ └──────┬──────┘ │  │
│        │        │  │
│ ┌──────▼──────┐ │ │
│ │ PDF Service  │ │ │
│ └──────┬───────┘ │ │
│        │         │ │
│ ┌──────▼───────┐ │ │
│ │ Storage      │ │ │
│ │ Service      │ │ │
│ └──────┬───────┘ │ │
└────────┼─────────┘ │
         │           │
         │ Uses      │
         ▼           │
┌─────────────────┐ │
│  Model Layer    │ │
│  (Data Models)  │ │
└────────┬────────┘ │
         │           │
         │           │
         ▼           │
┌─────────────────┐ │
│ External APIs   │◄┘
│ & Services      │
│                 │
│ - Job APIs      │
│ - OpenAI API    │
│ - Firebase      │
└─────────────────┘
```

---

## Notes for Documentation

1. **Use ASCII Art**: The flowcharts above use ASCII art which can be directly included in markdown documents.

2. **Mermaid Diagrams**: Section 11 includes a Mermaid diagram that can be rendered in many documentation tools (GitHub, GitLab, etc.).

3. **Customization**: You can modify these flowcharts to match your specific implementation details.

4. **Tools for Better Visualization**:
   - Draw.io (https://app.diagrams.net/)
   - Lucidchart
   - Mermaid Live Editor (https://mermaid.live/)
   - PlantUML

5. **For Presentations**: Convert these to images using diagram tools or screenshot them from Mermaid renderers.

---

**Last Updated**: [Current Date]  
**Version**: 1.0

