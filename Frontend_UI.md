📘 PsySense AI — Frontend UI Architecture (Refined & Professional)
🏗️ 1. Tech Stack (Frontend Only)
Framework: React (Latest with Hooks + Functional Components)
Language: TypeScript (strict mode)
Styling: Tailwind CSS
Routing: React Router
State (UI only): useState / useReducer (later Zustand/Redux optional)
Icons: Lucide / Heroicons
Charts: Recharts (lightweight)
🎨 2. Design System (Strict UI Rules)
🎨 Color System
Type	Color	Usage
Primary	#4A90E2	Buttons, highlights
Secondary	#7ED957	Positive states
Background	#F7F9FB	Main background
Surface	#FFFFFF	Cards
Text Primary	#1F2937	Main text
Text Secondary	#6B7280	Subtext
Danger	#EF4444	High risk
Warning	#F59E0B	Medium risk
🔤 Typography Scale (Tailwind-based)
Type	Class	Size
Heading	text-2xl / font-bold	24px
Subheading	text-lg / font-semibold	18px
Body	text-sm	14px
Caption	text-xs	12px

👉 Font: Inter, sans-serif

📏 Spacing System
Use Tailwind spacing: p-4, gap-4, rounded-2xl
Consistency > creativity
💬 3. Chat Module (Deep Component Spec)
🧱 ChatHeader.tsx
Props:
type ChatHeaderProps = {
  status: "online" | "listening" | "processing";
};
UI:
Left: App name (PsySense AI)
Right:
Status badge:
Green → Online
Blue → Listening
Gray → Processing
🧱 MessageList.tsx
Responsibility:
Scrollable container
Auto-scroll (latest message visible)
Behavior:
overflow-y-auto
flex flex-col gap-2
🧱 MessageBubble.tsx
Props:
type Message = {
  text: string;
  sender: "user" | "ai";
  timestamp: string;
};
Design Rules:
User → ml-auto bg-blue-500 text-white
AI → mr-auto bg-gray-200 text-black
Max width: max-w-[70%]
🧱 ChatInput.tsx
Features:
Controlled input
Enter = send
Button click = send
UI:
flex items-center gap-2
Input → flex-1 rounded-xl border p-2
🎤 VoiceInputButton.tsx
State:
type VoiceState = "idle" | "listening" | "processing";
Behavior:
Idle → mic icon
Listening → pulsing animation
Processing → spinner
Tailwind Example:
Listening: animate-pulse text-blue-500
🔄 Chat Flow (UI Logic)
Input (Text/Voice)
→ Show message instantly
→ Show typing indicator
→ Show AI response
📊 4. Dashboard Module
🧱 StatCard.tsx
Props:
type StatCardProps = {
  title: string;
  value: string;
  icon: ReactNode;
};
UI:
Card (rounded-2xl shadow p-4)
Icon left, value bold
🧱 RiskIndicator.tsx
Props:
type RiskLevel = "low" | "medium" | "high";
Color Mapping:
Low → Green
Medium → Yellow
High → Red
🧱 MoodChart.tsx
Behavior:
Simple line chart
Weekly data (static for now)
🧱 ActivityFeed.tsx
UI:
List of recent interactions
Each item:
Short text
Time
📜 5. History Module
🧱 SearchBar.tsx
Input + icon
border rounded-xl px-3 py-2
🧱 ChatList.tsx
Vertical list
Scrollable
🧱 ChatItem.tsx
Title (first message)
Timestamp (right aligned)
🧱 ChatViewer.tsx
Full chat render
Reuse MessageBubble
⚙️ 6. Settings Module
🧱 ProfileCard.tsx
Avatar
Name
Email
🧱 ThemeToggle.tsx
Switch button
Light ↔ Dark
🧱 LanguageSelector.tsx
Dropdown
Options: Bangla / English
🧱 LogoutButton.tsx
Danger style button
🧱 7. Global Components (Reusable)
Component	Usage
Button	primary / secondary
InputField	forms
Card	container
Modal	popup
Loader	spinner
Toast	alerts
ChatBubble	reuse
MicButton	voice
📱 8. Responsive Rules (Strict)
Desktop
Sidebar fixed (w-64)
Content flex
Mobile
Sidebar → hidden
Use hamburger menu
Chat → full width
🎤 9. Voice UI (Refined UX)
States:
Idle → Listening → Processing → Response
UX Rules:
Listening → glowing mic
Processing → spinner
Show text preview after voice
🔄 10. UI State Management (Frontend Only)

👉 Minimal approach:

const [messages, setMessages] = useState<Message[]>([]);
const [voiceState, setVoiceState] = useState<VoiceState>("idle");
⚡ 11. MVP UI Scope (Strict)
✅ Build Now:
Chat UI (Text + Voice button)
Sidebar navigation
Dashboard (cards only)
History UI
Settings UI
❌ Skip:
Real backend
Real AI
Voice processing logic