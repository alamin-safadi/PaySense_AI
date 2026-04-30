# 🧠 PsySense AI — Frontend UI Architecture

---

## 📘 Overview

This document defines the **frontend UI architecture** for PsySense AI.
It focuses on **UI/UX design, component structure, and frontend system design** using modern technologies.

The platform includes:

* AI-based conversation interface
* Mental health monitoring dashboard
* Risk-based doctor referral system
* Multi-role interfaces (User, Doctor, Admin)

---

# 🏗️ 1. Tech Stack (Frontend Only)

* **Framework:** React (Latest, Functional Components + Hooks)
* **Language:** TypeScript (strict mode)
* **Styling:** Tailwind CSS
* **Routing:** React Router
* **State (UI only):** useState / useReducer
* **Icons:** Lucide / Heroicons
* **Charts:** Recharts

---

# 🎨 2. Design System

## 🎨 Color System

| Type           | Color   | Usage               |
| -------------- | ------- | ------------------- |
| Primary        | #4A90E2 | Buttons, highlights |
| Secondary      | #7ED957 | Positive states     |
| Background     | #F7F9FB | Main background     |
| Surface        | #FFFFFF | Cards               |
| Text Primary   | #1F2937 | Main text           |
| Text Secondary | #6B7280 | Subtext             |
| Danger         | #EF4444 | High risk           |
| Warning        | #F59E0B | Medium risk         |

---

## 🔤 Typography

| Type       | Class                 | Size |
| ---------- | --------------------- | ---- |
| Heading    | text-2xl font-bold    | 24px |
| Subheading | text-lg font-semibold | 18px |
| Body       | text-sm               | 14px |
| Caption    | text-xs               | 12px |

**Font:** Inter, sans-serif

---

## 📏 Spacing System

* Use Tailwind spacing: `p-4`, `gap-4`, `rounded-2xl`
* Maintain consistency across all components

---

# 💬 3. Chat Module

## 🧱 ChatHeader.tsx

### Props:

```ts
type ChatHeaderProps = {
  status: "online" | "listening" | "processing";
};
```

### UI:

* Left: App name (PsySense AI)
* Right: Status badge

  * Green → Online
  * Blue → Listening
  * Gray → Processing

---

## 🧱 MessageList.tsx

### Responsibility:

* Scrollable container
* Auto-scroll to latest message

### Tailwind:

```
overflow-y-auto flex flex-col gap-2
```

---

## 🧱 MessageBubble.tsx

### Props:

```ts
type Message = {
  text: string;
  sender: "user" | "ai";
  timestamp: string;
};
```

### Design:

* User → `ml-auto bg-blue-500 text-white`
* AI → `mr-auto bg-gray-200 text-black`
* Max width → `max-w-[70%]`

---

## 🧱 ChatInput.tsx

### Features:

* Controlled input
* Enter = send
* Button click = send

---

## 🎤 VoiceInputButton.tsx

### State:

```ts
type VoiceState = "idle" | "listening" | "processing";
```

### Behavior:

* Idle → mic icon
* Listening → animation
* Processing → spinner

---

## 🔄 Chat Flow

```
Input (Text/Voice)
→ Show message instantly
→ Show typing indicator
→ Show AI response
```

---

# 📊 4. Dashboard Module

## 🧱 StatCard.tsx

### Props:

```ts
type StatCardProps = {
  title: string;
  value: string;
  icon: ReactNode;
};
```

---

## 🧱 RiskIndicator.tsx

```ts
type RiskLevel = "low" | "medium" | "high";
```

* Low → Green
* Medium → Yellow
* High → Red

---

## 🧱 RiskTrendCard.tsx

* Displays risk trend over time
* Color-coded (Green / Yellow / Red)

---

## 🧱 MoodChart.tsx

* Simple line chart
* Weekly static data

---

## 🧱 ActivityFeed.tsx

* Recent interactions
* Summary + timestamp

---

# 📜 5. History Module

## 🧱 SearchBar.tsx

* Input + icon
* `border rounded-xl px-3 py-2`

---

## 🧱 ChatList.tsx

* Scrollable conversation list

---

## 🧱 ChatItem.tsx

* Title + timestamp

---

## 🧱 ChatViewer.tsx

* Full chat render
* Reuse MessageBubble

---

# ⚙️ 6. Settings Module

## 🧱 ProfileCard.tsx

* Avatar, Name, Email

---

## 🧱 ThemeToggle.tsx

* Light / Dark switch

---

## 🧱 LanguageSelector.tsx

* Bangla / English

---

## 🧱 LogoutButton.tsx

* Danger style

---

# 🧱 7. Global Components

| Component  | Usage               |
| ---------- | ------------------- |
| Button     | Primary / Secondary |
| InputField | Forms               |
| Card       | Container           |
| Modal      | Popup               |
| Loader     | Spinner             |
| Toast      | Alerts              |
| ChatBubble | Reusable            |
| MicButton  | Voice               |

---

# 📱 8. Responsive Design

## Desktop

* Sidebar fixed (`w-64`)
* Flex layout

## Mobile

* Sidebar hidden
* Hamburger menu
* Chat full width

---

# 🎤 9. Voice UI

### States:

```
Idle → Listening → Processing → Response
```

### UX:

* Listening → glowing mic
* Processing → spinner
* Show preview text

---

# 🔄 10. State Management

```ts
const [messages, setMessages] = useState<Message[]>([]);
const [voiceState, setVoiceState] = useState<VoiceState>("idle");
```

---

# 🧑‍⚕️ 11. Doctor & Referral Module

## 🎯 Purpose

Provide risk-based referral to verified professionals.

---

## 🧱 DoctorList.tsx

* List of doctors
* Filters:

  * Location
  * Specialization
  * Availability

---

## 🧱 DoctorCard.tsx

```ts
type Doctor = {
  name: string;
  specialization: string;
  location: string;
  availability: string;
};
```

UI:

* Name
* Specialty
* Location
* View Profile button

---

## 🧱 DoctorProfile.tsx

* Full details
* Experience
* Contact / Call button

---

## 🧱 ReferralBanner.tsx

### Behavior:

* Show when risk = medium/high

### UI:

* Message: “We recommend talking to a professional”
* Button: “Find Doctor”

---

## 🔄 Referral Flow

```
User Chat → Risk Detected → Referral Banner → Doctor List → Profile → Contact
```

---

# 👥 12. User Roles (UI Scope)

## 👤 User

* Chat
* Dashboard
* History
* Referral

---

## 🧑‍⚕️ Doctor (Future)

* Profile management
* Availability update
* Incoming referrals

---

## 🛠️ Admin (Future)

* Doctor verification
* User monitoring
* Analytics dashboard

---

# ⚡ 13. MVP Scope

## ✅ Include

* Chat UI (Text + Voice)
* Dashboard (with risk indicator)
* History UI
* Settings UI
* Doctor List UI (basic)
* Referral Banner (UI only)

## ❌ Skip

* Backend integration
* AI processing
* Real voice processing

---

# 🧠 Final Note

This frontend architecture is:

* Scalable
* Maintainable
* Ready for full backend + AI integration

---
