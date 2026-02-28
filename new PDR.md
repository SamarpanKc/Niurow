\# NIUROW FINANCE — Product Requirement Document



> \*\*Version:\*\* 1.0

> \*\*Status:\*\* ✅ Approved for Development

> \*\*Author:\*\* Senior Product Manager, Niurow

> \*\*Date:\*\* 2025

> \*\*Classification:\*\* Confidential — Internal Use Only



---



\## Table of Contents



\- \[1. Executive Summary](#1-executive-summary)

\- \[2. Problem Statement](#2-problem-statement)

\- \[3. Target Users](#3-target-users)

\- \[4. Product Vision \& Principles](#4-product-vision--principles)

\- \[5. User Personas](#5-user-personas)

\- \[6. Core User Flows](#6-core-user-flows)

\- \[7. Feature List — MVP (V1)](#7-feature-list--mvp-v1)

\- \[8. Future Features (V2, V3, V4+)](#8-future-features-v2-v3-v4)

\- \[9. Non-Goals](#9-non-goals-what-we-are-not-building)

\- \[10. Edge Cases \& Handling](#10-edge-cases--handling)

\- \[11. Information Architecture](#11-information-architecture)

\- \[12. Screen-by-Screen Specification](#12-screen-by-screen-specification)

\- \[13. Data Model](#13-data-model)

\- \[14. Technical Architecture](#14-technical-architecture)

\- \[15. Success Metrics \& KPIs](#15-success-metrics--kpis)

\- \[16. Risk Assessment](#16-risk-assessment)

\- \[17. Launch Plan](#17-launch-plan)

\- \[18. Appendix](#18-appendix)



---



\## 1. Executive Summary



\*\*Niurow Finance\*\* is a personal finance management web application designed for young earners (18–30) globally who earn from diverse and often irregular income sources — freelancing, content creation, part-time jobs, gig work, and first salaries.



Unlike existing finance apps that are built for stable-income professionals in Western markets, Niurow Finance is built for the \*\*new generation of earners\*\* who:



\- Earn irregularly from multiple sources

\- Have never been taught money management

\- Find existing tools overwhelming, boring, or culturally irrelevant

\- Need guidance, not just tracking



\*\*Niurow Finance is not a banking app. It is a financial awareness tool.\*\*



The V1 product focuses on \*\*three core actions\*\*:



1\. \*\*Track\*\* where money comes and goes

2\. \*\*Understand\*\* spending behavior through insights

3\. \*\*Save\*\* toward meaningful goals



\### Company



| Field | Detail |

|-------|--------|

| Company Name | Niurow |

| Meaning | "Niu" = New, "Row" = Path → \*\*"New Path"\*\* |

| Founders | 2-person team |

| Location | Nepal (serving global users) |

| Model | Bootstrap (zero external funding) |

| Product Type | SaaS — Freemium Web App (PWA) |



---



\## 2. Problem Statement



\### The Problem



Young earners (18–30) globally are earning more than previous generations at their age — through freelancing, content creation, gig economy, part-time work, and early careers.



Yet they have:



\- ❌ No formal financial education

\- ❌ No habit of tracking income or expenses

\- ❌ No understanding of where their money disappears

\- ❌ No system for saving toward goals

\- ❌ No tool that speaks their language



\*\*The result:\*\*



\- 78% of young adults live paycheck to paycheck

\- Average savings rate for under-25: less than 5%

\- \\#1 stress factor for Gen Z: Money

\- Most quit budgeting apps within 7 days



\### Why Existing Solutions Fail



| Existing App | Why It Fails for Our Users |

|---|---|

| \*\*Mint / YNAB\*\* | US-centric, requires bank linking, complex setup, overwhelming UI |

| \*\*Wallet by BudgetBakers\*\* | Too many features, steep learning curve |

| \*\*Money Manager\*\* | Ugly UI, ad-heavy, feels like 2010 |

| \*\*Excel / Google Sheets\*\* | No insights, manual effort, boring, no mobile experience |

| \*\*Bank Apps\*\* | Only show transactions, no behavioral insights, no goals |

| \*\*Notes App\*\* | People try this. It fails within 3 days. |



\### The Core Insight



> \*\*Young people don't need a finance app. They need a money awareness companion that feels like a smart friend, not an accountant.\*\*



\### Opportunity



\- 1.8 billion people aged 18–30 worldwide

\- 60%+ now earn from non-traditional sources

\- Personal finance app market: $1.57B (2024) → $3.2B (2028)

\- No dominant player for young/irregular earners

\- \*\*Gap: Beautiful + Simple + Global + Youth-focused = EMPTY\*\*



---



\## 3. Target Users



\### Primary Audience



| Attribute | Detail |

|-----------|--------|

| Age | 18–28 years old |

| Income | Irregular or early-career (any currency) |

| Sources | Freelancing, content creation, part-time jobs, gig work, allowances, first salaries |

| Tech Comfort | Smartphone-first, comfortable with apps |

| Location | Global (South Asia priority, then worldwide) |

| Behavior | Spends impulsively, wants to save but doesn't know how, never used a finance app successfully |

| Language | English (V1) |



\### Secondary Audience



| Attribute | Detail |

|-----------|--------|

| Age | 28–35 years old |

| Income | Stable but poorly managed |

| Sources | Full-time job + side hustles |

| Behavior | Has tried budgeting apps, quit all of them |

| Need | Something simpler that actually sticks |



\### Who This Is NOT For



\- ❌ High-net-worth individuals managing investments

\- ❌ Business owners tracking business finances

\- ❌ People who want bank account syncing (V1)

\- ❌ Users needing tax preparation tools

\- ❌ Financial professionals



---



\## 4. Product Vision \& Principles



\### Vision Statement



> \*\*"Make every young person financially aware in under 2 minutes a day."\*\*



\### Design Principles



\#### 1. TWO-TAP RULE

Any primary action must complete in ≤ 2 taps.

Adding expense: Tap amount → Tap category → Done.

No forms. No friction.



\#### 2. INSIGHT OVER DATA

Don't just show numbers. Tell stories.

\- ❌ "Food: Rs.3,500"

\- ✅ "You spent 40% of income on food — that's Rs.800 more than last week"



\#### 3. ENCOURAGE, NEVER SHAME

\- ❌ "You overspent this month!"

\- ✅ "Tough month? Let's plan a better next week together"



\#### 4. BEAUTIFUL BY DEFAULT

Every screen should feel worth screenshotting. Premium feel at zero price. Design IS the feature.



\#### 5. PROGRESSIVE COMPLEXITY

\- Day 1: Just track expenses

\- Week 2: See your first insights

\- Month 1: Set goals

\- Month 2: Understand patterns

\- Never overwhelm. Reveal features as user matures.



\#### 6. OFFLINE-FIRST THINKING

Core tracking works without internet. Sync when connection available. Critical for users in developing regions.



\#### 7. CURRENCY AGNOSTIC

Works with any currency worldwide. User sets their currency once during onboarding. No hardcoded currency assumptions.



---



\## 5. User Personas



\### Persona 1: Aarav (Primary)



| Field | Detail |

|-------|--------|

| Name | Aarav, 21 |

| Location | Kathmandu, Nepal |

| Occupation | IT Student + Freelance Designer |

| Income | Irregular — $100–400/month (Fiverr, local clients, family allowance) |



\*\*Behavior:\*\*

\- Gets paid randomly — sometimes 3 payments in a week, then nothing for 2 weeks

\- Spends on food, transport, phone recharge, hanging out with friends

\- Wants to buy a laptop ($600) but never saves enough

\- Has tried writing expenses in Notes app — quit in 4 days

\- Checks Instagram 47 times a day but won't open an ugly app



\*\*Frustrations:\*\*

\- "I made $300 last month but I have $20 left. WHERE DID IT GO?"

\- "Budgeting apps ask too many questions. I just want to type 500 and move on"

\- "Every app feels like it's made for American adults with bank accounts"



\*\*What He Needs:\*\*

\- 10-second expense logging

\- Monthly reality check (income vs spending)

\- Laptop savings goal with progress tracking

\- Someone/something to tell him "stop ordering delivery food"



\*\*Success =\*\* He opens the app daily for 30+ days



---



\### Persona 2: Maria (Secondary)



| Field | Detail |

|-------|--------|

| Name | Maria, 24 |

| Location | Manila, Philippines |

| Occupation | Virtual Assistant + Etsy Seller |

| Income | Semi-regular — $500–900/month (VA salary + variable Etsy income) |



\*\*Behavior:\*\*

\- Has two income streams in different payment cycles

\- Pays rent, sends money to family, saves for travel

\- Used YNAB for 2 months — found it exhausting

\- Wants something that "just works"



\*\*Frustrations:\*\*

\- "I need to see all my income sources in one place"

\- "I want to know: can I afford this trip in 3 months?"

\- "Stop making me categorize every tiny purchase"



\*\*What She Needs:\*\*

\- Multi-source income tracking

\- Goal: "Bali Trip — $800 by October"

\- Weekly summary: "You're on track" or "You need to cut back"



\*\*Success =\*\* She hits her savings goal using Niurow



---



\### Persona 3: Jake (Edge Case — Stable Earner)



| Field | Detail |

|-------|--------|

| Name | Jake, 27 |

| Location | Lagos, Nigeria |

| Occupation | Junior Software Developer |

| Income | Regular — $700/month salary |



\*\*Behavior:\*\*

\- Fixed salary but still broke by month end

\- Lifestyle inflation — earns more, spends more

\- Knows he should invest but doesn't know where to start

\- Tried Mint — couldn't link his Nigerian bank



\*\*Frustrations:\*\*

\- "I earn decent money but I literally have nothing saved"

\- "I need someone to tell me I'm spending too much on Uber"

\- "I'm not American. Why does every app assume I am?"



\*\*What He Needs:\*\*

\- Spending breakdown by category

\- "You spend 22% on transport — national average is 12%"

\- Month-over-month comparison



\*\*Success =\*\* He reduces unnecessary spending by 15% in 3 months



---



\## 6. Core User Flows



\### Flow 1: Onboarding (First-Time User)



\*\*Goal:\*\* Get user to log first expense within 90 seconds

Step 1: Welcome Screen

→ "Niurow Finance — Your New Path"

→ \[Get Started]



Step 2: Sign Up

→ Google OAuth (ONE TAP signup)

→ Email/Password (fallback)



Step 3: Currency Selection (Step 1/3)

→ Auto-detect based on locale

→ Search/select from list (USD, NPR, PHP, NGN, INR...)



Step 4: Income Type (Step 2/3)

→ Multi-select: Freelancing, Full-time job, Content/YT,

Part-time, Allowance, Gig work, Other



Step 5: Approximate Income (Step 3/3)

→ Simple number input

→ "Don't worry, this is just to personalize your insights"



Step 6: Ready Screen

→ "Log your first expense to start your new path"

→ \[+ Add Expense] ← Direct CTA



text



&nbsp;   → Goes to Add Expense Flow

text





\*\*Total Time:\*\* < 90 seconds

\*\*Total Taps:\*\* < 8

\*\*Data Collected:\*\* Currency, income type, approximate income



---



\### Flow 2: Add Expense (Primary Action)



\*\*Goal:\*\* Log an expense in under 5 seconds



> ⚠️ \*\*THIS IS THE MOST CRITICAL FLOW IN THE ENTIRE APP.\*\*

> If this feels slow, users will quit.

Step 1: Tap \[+] button (always visible, bottom center, floating)



Step 2: Amount Input

→ Number pad opens immediately

→ Cursor already active

→ Type amount (e.g., 500)



Step 3: Category Quick-Pick (visual icon grid)

→ 🍔 Food 🚗 Transport 🛒 Shopping

→ 🎮 Fun 📱 Tech 🏠 Rent

→ 📚 Edu 💊 Health 📦 Other



Step 4: Optional Fields (collapsed by default)

→ Note: \[optional text, max 200 chars]

→ Date: \[defaults to today]



Step 5: Tap \[Save ✓]



text





\*\*Interaction Timeline:\*\*

1\. Tap \[+] button → 0.5s

2\. Type amount: 500 → 1.5s

3\. Tap category icon: 🍔 Food → 0.5s

4\. Tap \[Save ✓] → 0.5s

5\. \*\*TOTAL: 3 seconds\*\*



\*\*After Save:\*\*

\- Subtle success animation (confetti/checkmark)

\- Return to home screen

\- Updated balance visible immediately

\- Undo option for 5 seconds (toast notification)



---



\### Flow 3: Add Income



\*\*Goal:\*\* Log income with source identification

Step 1: Tap \[+] button

Step 2: Long press OR swipe up → Select \[💰 Income]

Step 3: Amount Input (same as expense)

Step 4: Source Quick-Pick:

→ 💼 Salary 🎨 Freelance

→ 📹 Content 🎯 Gig Work

→ 🎁 Gift 📦 Other

Step 5: Optional: Client/Note

Step 6: Date (defaults to today)

Step 7: \[Save ✓]



text





\*\*After Save:\*\*

\- Celebration animation (slightly bigger than expense)

\- "Nice! 💰 +$15,000 from Freelance"

\- Updated income total on home screen



---



\### Flow 4: View Dashboard / Insights



\*\*Goal:\*\* Understand financial health in 10 seconds



The home dashboard shows:



1\. \*\*Monthly Summary Card\*\*

&nbsp;  - Income total

&nbsp;  - Expense total

&nbsp;  - Net balance (green if positive, red if negative)

&nbsp;  - Progress bar (% of income spent)



2\. \*\*Spending Breakdown\*\*

&nbsp;  - Donut/pie chart by category

&nbsp;  - Category list with percentage and amount



3\. \*\*Insight of the Day\*\*

&nbsp;  - Rule-based personalized insight

&nbsp;  - Paired with actionable tip



4\. \*\*Recent Transactions\*\*

&nbsp;  - Last 5 transactions (combined income + expense)

&nbsp;  - Grouped by date

&nbsp;  - Color coded (green for income, red for expense)



---



\### Flow 5: Create Savings Goal



\*\*Goal:\*\* Set a meaningful savings target

Step 1: Go to Goals tab

Step 2: Tap \[+ New Goal]

Step 3: Enter Goal Name (e.g., "New Laptop")

Step 4: Enter Target Amount (e.g., $600)

Step 5: Select Target Date (e.g., October 2025)

Step 6: Select Icon (auto-suggested, changeable)

Step 7: System shows: "You'll need to save $120/month

to reach this goal" (auto-calculated)

Step 8: Tap \[Create Goal ✓]



text





---



\### Flow 6: Add Money to Goal

Step 1: Go to Goal detail

Step 2: Tap \[+ Add to Goal]

Step 3: Enter amount OR tap quick amount ($10, $25, $50, $100)

Step 4: \[Save ✓]

Step 5: See updated progress:

→ Progress bar animation

→ "58% complete"

→ "At this rate, you'll reach your goal by September 15!"

→ "🔥 12-day saving streak"



---



\## 7. Feature List — MVP (V1)



\### Priority Definitions



| Priority | Meaning |

|----------|---------|

| \*\*P0\*\* | Must have for launch. App doesn't work without it. |

| \*\*P1\*\* | Should have for launch. Ship if time permits. |

| \*\*P2\*\* | Nice to have. Can launch without it. |



---



\### Authentication



| Feature | Priority | Complexity |

|---------|----------|------------|

| Google OAuth signup/login | P0 | Low |

| Email/Password signup/login | P0 | Low |

| Session persistence (stay logged in) | P0 | Low |



\### Onboarding



| Feature | Priority | Complexity |

|---------|----------|------------|

| Currency selector | P0 | Low |

| Income type selector (multi-select) | P0 | Low |

| Approximate monthly income input | P0 | Low |

| Auto-locale currency detection | P1 | Medium |



\### Expense Tracking



| Feature | Priority | Complexity |

|---------|----------|------------|

| Add expense (amount input) | P0 | Low |

| Category selection (9 default categories) | P0 | Low |

| Optional note (max 200 chars) | P1 | Low |

| Date selector (defaults to today) | P0 | Low |

| Edit expense | P0 | Low |

| Delete expense | P0 | Low |

| Undo delete (5-second toast) | P1 | Low |



\*\*Default Expense Categories (9):\*\*



| Icon | Name | Examples |

|------|------|----------|

| 🍔 | Food | Meals, groceries, delivery, snacks |

| 🚗 | Transport | Bus, taxi, fuel, ride-share |

| 🛒 | Shopping | Clothes, electronics, accessories |

| 🎮 | Entertainment | Movies, games, subscriptions, outings |

| 📱 | Tech/Phone | Recharge, data, apps, repairs |

| 🏠 | Rent/Housing | Rent, utilities, electricity |

| 📚 | Education | Books, courses, tuition, supplies |

| 💊 | Health | Medicine, doctor, gym |

| 📦 | Other | Anything that doesn't fit above |



\### Income Tracking



| Feature | Priority | Complexity |

|---------|----------|------------|

| Add income (amount input) | P0 | Low |

| Source selection (6 default sources) | P0 | Low |

| Optional client/note | P1 | Low |

| Date selector (defaults to today) | P0 | Low |

| Edit income | P0 | Low |

| Delete income | P0 | Low |



\*\*Default Income Sources (6):\*\*



| Icon | Name |

|------|------|

| 💼 | Salary |

| 🎨 | Freelance |

| 📹 | Content Creation |

| 🎯 | Gig Work |

| 🎁 | Gift/Allowance |

| 📦 | Other |



\### Dashboard



| Feature | Priority | Complexity |

|---------|----------|------------|

| Monthly summary (income, expenses, balance) | P0 | Medium |

| Spending breakdown (donut chart by category) | P0 | Medium |

| Percentage per category | P0 | Medium |

| Recent transactions list (last 5) | P0 | Low |

| Color coded entries (green/red) | P0 | Low |

| Period toggle (this week / this month / last month) | P1 | Low |



\### Insights Engine



| Feature | Priority | Complexity |

|---------|----------|------------|

| Daily insight card (rule-based, not AI) | P0 | Medium |

| Actionable tip paired with each insight | P1 | Low |

| Weekly summary card | P1 | Medium |



\### Savings Goals



| Feature | Priority | Complexity |

|---------|----------|------------|

| Create goal (name, amount, target date, icon) | P0 | Medium |

| Auto-calculated monthly savings target | P0 | Low |

| Add money to goal (quick amounts + custom) | P0 | Low |

| Progress bar visualization | P0 | Medium |

| Percentage complete display | P0 | Low |

| Projected completion date | P0 | Medium |

| Edit/Delete goal | P0 | Low |

| Multiple goals (max 5 active) | P1 | Low |

| Saving streak counter | P1 | Low |



\### Transaction History



| Feature | Priority | Complexity |

|---------|----------|------------|

| Full chronological list | P0 | Low |

| Filter by type (Income / Expense / All) | P1 | Low |

| Filter by category | P1 | Low |

| Filter by date range | P1 | Medium |

| Search transactions | P2 | Medium |



\### Settings



| Feature | Priority | Complexity |

|---------|----------|------------|

| Change currency | P0 | Low |

| Edit profile (name) | P1 | Low |

| Custom categories (rename defaults, add max 3) | P2 | Medium |

| Dark/Light mode toggle (default: follow system) | P1 | Low |

| Export data (CSV) | P2 | Medium |

| Delete account (with confirmation) | P0 | Low |

| Logout | P0 | Low |

| Privacy policy link | P0 | Low |

| Terms of service link | P0 | Low |



\### PWA Support



| Feature | Priority | Complexity |

|---------|----------|------------|

| Installable on mobile home screen | P0 | Medium |

| App-like experience (no browser bar, splash screen) | P0 | Medium |

| Offline expense adding (queue locally, sync on reconnect) | P1 | High |



---



\## 8. Future Features (V2, V3, V4+)



\### Version 2 (Month 4–6 after launch)



\- Recurring expenses (rent, subscriptions) — set once, auto-logs monthly

\- Budget limits per category — "Set $200/month limit for Food"

\- Warning at 80%, alert at 100%

\- Month-over-month comparison charts

\- Income trend visualization

\- Spending heatmap (calendar view)

\- Multi-language support (Nepali, Hindi, Filipino, Spanish)

\- Push notifications for daily reminders

\- Photo receipt attachment



\### Version 3 (Month 7–12 after launch)



\- AI-powered insights (GPT/Gemini integration)

&nbsp; - Personalized financial advice

&nbsp; - Anomaly detection ("Unusual $500 expense")

&nbsp; - Predictive: "At this rate, you'll run out by 25th"

\- Premium tier (Niurow Pro)

&nbsp; - Advanced analytics

&nbsp; - Unlimited goals

&nbsp; - AI advisor

&nbsp; - Custom categories (unlimited)

&nbsp; - Priority support

\- Community features

&nbsp; - Anonymous spending comparisons

&nbsp; - "Average person your age saves X%"

\- Debt tracking — "I owe Ravi $50" / "Ravi owes me $30"

\- Shared goals — save together with friends (trip fund)



\### Version 4+ (Year 2)



\- Native mobile app (Flutter)

\- Bank/wallet integration (where available)

\- Investment education module

\- Financial health score

\- Niurow Business (separate product)



---



\## 9. Non-Goals (What We Are NOT Building)



This section is as important as the feature list. It prevents scope creep.



| Non-Goal | Explanation |

|----------|-------------|

| ❌ \*\*NOT a banking app\*\* | We do not connect to banks, move money, or process payments. Users manually log entries. |

| ❌ \*\*NOT an investment platform\*\* | We do not provide investment advice, stock tracking, or portfolio management in V1. |

| ❌ \*\*NOT a bill payment tool\*\* | We do not pay bills, send money, or integrate with payment gateways (except for our own premium subscription in V2+). |

| ❌ \*\*NOT a crypto tracker\*\* | No blockchain, no crypto portfolio features. |

| ❌ \*\*NOT a social network\*\* | No profiles, no followers, no social feed. Privacy is core to financial data. |

| ❌ \*\*NOT an accounting tool\*\* | No invoicing, no tax calculations, no business expense management. |

| ❌ \*\*NOT AI-powered in V1\*\* | Insights are rule-based algorithms. AI comes in V3 when we have user data to make it meaningful. |

| ❌ \*\*NOT multi-currency accounts\*\* | We support display in any single currency. We do NOT do currency conversion, multi-currency accounts, or forex. |

| ❌ \*\*NOT a native mobile app in V1\*\* | Web app (PWA) first. Native comes after product-market fit is proven. |

| ❌ \*\*NOT building an admin dashboard in V1\*\* | Analytics via Vercel Analytics + Supabase dashboard. No custom admin panel yet. |



---



\## 10. Edge Cases \& Handling



| Edge Case | Handling |

|-----------|----------|

| User enters $0 expense | Block submission. Show: "Amount must be greater than zero" |

| User enters very large amount (>$100,000) | Allow up to 99,999,999. Show confirmation dialog: "Are you sure? $1,000,000" |

| User enters negative amount | Block. Only positive numbers allowed. System determines +/- by type (income vs expense). |

| User adds expense for past date | Allow past dates up to 1 year back. Block future dates for expenses. |

| User adds income for future date | Allow. Display with visual indicator "upcoming" for future-dated income. |

| User has no transactions yet | Show empty state with friendly illustration: "Your financial journey starts with one entry. \[+ Add your first expense]" |

| User hasn't opened app in 7+ days | Send gentle notification (if permitted): "Hey! Your money didn't stop moving. Quick 2-min catch up? 📊" |

| User deletes all data | Confirmation dialog requiring user to type "DELETE". "This will permanently delete all your data. This cannot be undone." |

| Goal amount changed after progress | Recalculate monthly target. Keep existing savings intact. Show "New target: $X/month" |

| Goal deadline passed without completion | Don't auto-delete. Show: "This goal was due Oct 15. You're at 78%. \[Extend deadline] \[Archive]" |

| Currency with no decimals (JPY, KRW) | Respect currency standards. JPY: ¥1500 (no decimals). USD: $15.00 (2 decimals). NPR: Rs.1,500 (no decimals) |

| User switches currency | Show warning: "Changing currency won't convert existing amounts. Past entries stay as-is." Historical data keeps original values. |

| Offline mode | Queue transactions locally with visual indicator: "📡 1 entry waiting to sync." Auto-sync on reconnect. |

| Simultaneous edits (same account, 2 tabs) | Last-write-wins for V1. Not critical since personal app (single user). |

| Duplicate email signup | Detect and show: "Account exists. \[Login instead]" |

| Slow network | Optimistic UI updates. Show entry immediately, sync in background. If sync fails, show retry option. |

| Transaction list grows very large (1000+) | Paginate: Load 50 at a time. Virtual scrolling for performance. |

| Decimal precision / floating point | Store as integers internally (cents/paisa). $15.50 stored as 1550. Display converted. |

| Session expires | Silent token refresh. If refresh fails, redirect to login: "Please login again. Your data is safe." |

| Special characters in notes | Sanitize all text inputs. Allow unicode (emojis OK). Strip HTML/scripts. Max 200 characters. |

| Screen reader / Accessibility | All icons have aria-labels. Color not sole indicator. Minimum contrast ratios met. Keyboard navigable. |



---



\## 11. Information Architecture



\### Sitemap



NIUROW FINANCE

│

├── 🔐 AUTH

│ ├── /login

│ ├── /signup

│ └── /onboarding

│ ├── Step 1: Currency

│ ├── Step 2: Income Type

│ └── Step 3: Approximate Income

│

├── 🏠 HOME (Dashboard) ← / (root after login)

│ ├── Monthly Summary Card

│ ├── Spending Breakdown Chart

│ ├── Insight Card

│ ├── Recent Transactions (5)

│ └── \[+ Add] FAB Button

│

├── 📝 ADD TRANSACTION ← /add

│ ├── Expense Mode (default)

│ └── Income Mode

│

├── 📋 HISTORY ← /history

│ ├── Full Transaction List

│ ├── Filters (Type, Category, Date)

│ └── Search

│

├── 🎯 GOALS ← /goals

│ ├── Active Goals List

│ ├── Create Goal ← /goals/new

│ ├── Goal Detail ← /goals/:id

│ └── Add to Goal

│

├── 📊 INSIGHTS ← /insights

│ ├── Weekly Summary

│ ├── Category Trends

│ └── Tips

│

├── ⚙️ SETTINGS ← /settings

│ ├── Profile

│ ├── Currency

│ ├── Categories

│ ├── Appearance (Dark/Light)

│ ├── Export Data

│ ├── Privacy Policy

│ ├── Delete Account

│ └── Logout

│

└── 📄 STATIC PAGES

├── /landing (marketing page for logged-out users)

├── /privacy

└── /terms



\### Navigation Structure



\*\*Bottom Tab Bar (Mobile):\*\*



| 🏠 Home | 📋 List | ➕ Add | 🎯 Goals | ⚙️ More |

|---------|---------|--------|----------|---------|



The \*\*\[➕ Add]\*\* button is prominently centered and visually distinct.



---



\## 12. Screen-by-Screen Specification



\### Screen 1: Landing Page (Marketing — Pre-Login)



\*\*Purpose:\*\* Convert visitor to signup

\*\*URL:\*\* `niurow.com` (or `/landing` for logged-out users)



\*\*Content Sections:\*\*



1\. \*\*Hero Section\*\*

&nbsp;  - Headline: "Know Where Your Money Goes"

&nbsp;  - Subhead: "The dead-simple finance tracker for young earners. No bank linking. No complexity. Just clarity."

&nbsp;  - Primary CTA: \[Start Free — Takes 60 seconds]

&nbsp;  - Secondary text: "No credit card needed. Free forever."

&nbsp;  - Hero image: App mockup on phone



2\. \*\*Social Proof Section\*\* (after first 100 users)

&nbsp;  - "Trusted by X young earners in Y countries"

&nbsp;  - 3 testimonial cards



3\. \*\*Feature Highlights\*\* (3 cards)

&nbsp;  - "Track in 3 seconds" + icon

&nbsp;  - "See where money goes" + icon

&nbsp;  - "Save for what matters" + icon



4\. \*\*Final CTA\*\*

&nbsp;  - "Your money story starts today"

&nbsp;  - \[Get Started Free]



5\. \*\*Footer\*\*

&nbsp;  - © 2025 Niurow

&nbsp;  - Privacy Policy | Terms | Contact



\*\*Design Notes:\*\*

\- Dark theme hero section

\- Gradient accent (teal → emerald)

\- Smooth scroll animations

\- Mobile-first layout

\- Load time: < 2 seconds



---



\### Screen 2: Home Dashboard



\*\*Purpose:\*\* Financial snapshot + quick actions

\*\*URL:\*\* `/` (authenticated root)



\*\*Layout Components:\*\*



1\. \*\*Header\*\*

&nbsp;  - "Good evening, Aarav 👋"

&nbsp;  - Month selector: ◀ June 2025 ▶



2\. \*\*Balance Card\*\*

&nbsp;  - Income: $1,200

&nbsp;  - Expenses: $890

&nbsp;  - Balance: $310 ✓

&nbsp;  - Progress bar: 74% spent



3\. \*\*Spending Breakdown\*\*

&nbsp;  - Donut chart (interactive)

&nbsp;  - Category list with emoji, name, amount, percentage



4\. \*\*Insight Card\*\*

&nbsp;  - Daily insight text

&nbsp;  - Actionable tip



5\. \*\*Recent Transactions\*\*

&nbsp;  - Grouped by date (Today, Yesterday, etc.)

&nbsp;  - Shows type emoji, name, and amount (+/-)

&nbsp;  - \[View All Transactions →] link



6\. \*\*FAB Button\*\* — \[+] floating at bottom center



\*\*Interactions:\*\*

\- Swipe left/right on month selector to change month

\- Tap any category → filtered transaction list

\- Tap insight card → insights page

\- Tap any transaction → edit modal

\- Tap FAB \[+] → add transaction flow

\- Pull down to refresh



\*\*States:\*\*

\- \*\*Empty:\*\* Illustration + "Add your first expense to see your dashboard"

\- \*\*Loading:\*\* Skeleton screens (not spinners)

\- \*\*Error:\*\* "Couldn't load data. \[Retry]"



---



\### Screen 3: Goals



\*\*Purpose:\*\* View and manage savings goals

\*\*URL:\*\* `/goals`



\*\*Layout Components:\*\*



1\. \*\*Active Goals List\*\* — Each goal card shows:

&nbsp;  - Icon + Goal Name

&nbsp;  - Progress bar with amount ($480/$600)

&nbsp;  - Percentage complete

&nbsp;  - Streak counter (if applicable)

&nbsp;  - Estimated completion date

&nbsp;  - \[+ Add $] button



2\. \*\*Create New Goal\*\* — Dashed outline card

&nbsp;  - \[+ Create New Goal]



3\. \*\*Completed Goals Section\*\*

&nbsp;  - Archived goals with ✅ indicator

&nbsp;  - Completion date shown



\*\*Empty State:\*\*

\- "You haven't set any savings goals yet. What are you dreaming of? 🎯"

\- \[Create Your First Goal]



\*\*Rules:\*\*

\- Maximum 5 active goals (V1)

\- Completed goals move to bottom section

\- Goals sorted by closest deadline first

\- Streak breaks if no addition for 3+ days



---



\## 13. Data Model



\### Table: `users`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| email | VARCHAR | UNIQUE, NOT NULL |

| name | VARCHAR | NOT NULL |

| currency\_code | VARCHAR(3) | NOT NULL (e.g., USD, NPR, PHP) |

| currency\_symbol | VARCHAR(5) | NOT NULL (e.g., $, Rs., ₱) |

| income\_types | TEXT\[] | Array of selected types |

| approx\_income | INTEGER | In smallest currency unit |

| theme | VARCHAR | 'dark' \\| 'light' \\| 'system' |

| created\_at | TIMESTAMP | DEFAULT NOW() |

| updated\_at | TIMESTAMP | DEFAULT NOW() |

| last\_active\_at | TIMESTAMP | |



---



\### Table: `transactions`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| user\_id | UUID | FK → users.id |

| type | VARCHAR | 'income' \\| 'expense' |

| amount | INTEGER | Stored in smallest unit ($15.50 → 1550) |

| category | VARCHAR | NOT NULL |

| note | VARCHAR(200) | NULLABLE |

| transaction\_date | DATE | NOT NULL |

| created\_at | TIMESTAMP | DEFAULT NOW() |

| updated\_at | TIMESTAMP | DEFAULT NOW() |



\*\*Indexes:\*\*

\- `(user\_id, transaction\_date DESC)`

\- `(user\_id, type, transaction\_date DESC)`

\- `(user\_id, category)`



---



\### Table: `categories`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| user\_id | UUID | FK → users.id |

| name | VARCHAR | NOT NULL |

| icon | VARCHAR | Emoji or icon code |

| type | VARCHAR | 'income' \\| 'expense' |

| is\_default | BOOLEAN | DEFAULT false |

| sort\_order | INTEGER | For display ordering |

| created\_at | TIMESTAMP | DEFAULT NOW() |



> \*\*Note:\*\* Default categories are seeded per user on signup. Users can add up to 3 custom categories in V1.



---



\### Table: `goals`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| user\_id | UUID | FK → users.id |

| name | VARCHAR | NOT NULL |

| icon | VARCHAR | Emoji |

| target\_amount | INTEGER | In smallest currency unit |

| saved\_amount | INTEGER | DEFAULT 0 |

| target\_date | DATE | NOT NULL |

| status | VARCHAR | 'active' \\| 'completed' \\| 'archived' |

| streak\_count | INTEGER | DEFAULT 0 |

| last\_saved\_at | DATE | NULLABLE |

| created\_at | TIMESTAMP | DEFAULT NOW() |

| updated\_at | TIMESTAMP | DEFAULT NOW() |



---



\### Table: `goal\_entries`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| goal\_id | UUID | FK → goals.id |

| user\_id | UUID | FK → users.id |

| amount | INTEGER | In smallest currency unit |

| entry\_date | DATE | NOT NULL |

| created\_at | TIMESTAMP | DEFAULT NOW() |



---



\### Table: `insights\_log`



| Column | Type | Constraints |

|--------|------|-------------|

| id | UUID | PRIMARY KEY |

| user\_id | UUID | FK → users.id |

| insight\_type | VARCHAR | Type of insight generated |

| insight\_text | TEXT | The insight message |

| shown\_at | TIMESTAMP | When it was displayed |

| dismissed | BOOLEAN | DEFAULT false |



> \*\*Note:\*\* Tracks which insights were shown to avoid repetition and measure engagement.



---



\### Security



\*\*Row Level Security (RLS) — Supabase:\*\*

\- Every table has RLS enabled

\- Users can ONLY read/write their OWN data

\- Policy: `auth.uid() = user\_id`



---



\## 14. Technical Architecture



\### Architecture Overview



┌──────────────────────────────────────────┐

│ CLIENT (Browser / PWA) │

│ │

│ Next.js 14+ (App Router) │

│ ├── Tailwind CSS (styling) │

│ ├── Recharts (charts/graphs) │

│ ├── Framer Motion (animations) │

│ ├── Lucide React (icons) │

│ ├── Supabase Client SDK │

│ │ └── Auth + Database + Realtime │

│ └── PWA Service Worker │

│ └── Offline queue + Caching │

│ │

└──────────────────┬───────────────────────┘

│ HTTPS

▼

┌──────────────────────────────────────────┐

│ SUPABASE (Backend) │

│ │

│ ├── PostgreSQL Database (RLS enabled) │

│ ├── Auth (Google OAuth + Email) │

│ ├── Edge Functions (Insights engine) │

│ ├── Realtime (Sync across tabs) │

│ └── Storage (Future: receipts) │

│ │

└──────────────────────────────────────────┘



┌──────────────────────────────────────────┐

│ HOSTING: Vercel (Free Tier) │

│ │

│ ├── Next.js deployment │

│ ├── Automatic HTTPS │

│ ├── Global CDN │

│ ├── Vercel Analytics (free) │

│ └── Custom domain: niurow.com │

│ │

└──────────────────────────────────────────┘



\### Tech Stack Summary



| Layer | Technology |

|-------|-----------|

| Framework | Next.js 14+ (App Router) |

| Language | TypeScript |

| Styling | Tailwind CSS |

| Charts | Recharts |

| Icons | Lucide React |

| Animations | Framer Motion |

| Auth | Supabase Auth |

| Database | Supabase (PostgreSQL) |

| Hosting | Vercel (Free tier) |

| Domain | Custom domain (~$10-12/year) |

| PWA | next-pwa |

| State Management | React Context (V1), Zustand (if needed) |

| Analytics | Vercel Analytics |

| Error Tracking | Sentry (Free tier) |



\### Cost Analysis (V1)



| Service | Monthly Cost |

|---------|-------------|

| Vercel Hosting | $0 (free tier) |

| Supabase | $0 (free: 50K users, 500MB database, 5GB bandwidth) |

| Domain | ~$1/month ($12/year) |

| Google OAuth | $0 |

| All open-source libraries | $0 |

| \*\*Total Monthly\*\* | \*\*~$1/month\*\* |

| \*\*Total Yearly\*\* | \*\*~$12/year\*\* |



---



\### Insights Engine (Rule-Based, V1)



The Insights Engine generates personalized financial insights \*\*without AI\*\*. Pure logic.



| Rule | Trigger | Output |

|------|---------|--------|

| \*\*Top Category\*\* | User has 10+ expenses this month | "{Category} is your #1 expense at {percent}% — that's {currency}{amount} this month" |

| \*\*Spending Trend\*\* | User has 2+ weeks of data | "Your spending is {up/down} {percent}% compared to last week" |

| \*\*Income vs Expense Ratio\*\* | User has both income and expenses | If >90%: "You're spending {percent}% of income. Try to keep it under 80%" / If <50%: "Great! You're keeping {percent}% of your income. Keep it up! 🎉" |

| \*\*Streak Celebration\*\* | Consecutive daily logging | 7 days: "7-day tracking streak! 🔥" / 14 days: "2 weeks straight! 🌟 Most people quit by now" / 30 days: "30 DAYS! 🏆 Top 5% of financially aware people" |

| \*\*Goal Progress\*\* | Active goal with entries | "At your current pace, you'll reach {goal\_name} by {projected\_date} — {ahead/behind} schedule" |

| \*\*Irregular Income Alert\*\* | Income variance >30% month-over-month | "Your income varied by {percent}% this month. With irregular income, try saving more in high months" |

| \*\*No Activity Nudge\*\* | No transaction for 3+ days | "It's been {days} days since your last entry. Even a quick log helps! 📝" |

| \*\*Category Spike\*\* | Any category >40% higher than user average | "{Category} spending spiked {percent}% this week — {amount} vs your usual {avg}" |



\*\*Insight Display Rules:\*\*

\- Show 1 insight per day on dashboard

\- Rotate through applicable rules

\- Never repeat same insight 2 days in a row

\- Prioritize actionable insights over celebrations

\- Track which insights were shown (`insights\_log` table)



---



\## 15. Success Metrics \& KPIs



\### Primary Metrics (North Star)



| Metric | Month 1 | Month 3 | Month 6 | Month 12 |

|--------|---------|---------|---------|----------|

| \*\*Daily Active Users (DAU)\*\* | 50 | 500 | 2,000 | 10,000 |

| \*\*D7 Retention\*\* (% active 7 days after signup) | — | 40%+ | 40%+ | 40%+ |

| \*\*Transactions per user per week\*\* | — | 5+ | 5+ | 5+ |



> \*\*Industry average D7 retention for finance apps: 15–20%.\*\* Our target is 2x through superior UX.



\### Secondary Metrics



| Metric | Target | Why It Matters |

|--------|--------|---------------|

| Signup → First Expense Time | < 90 seconds | Measures onboarding friction |

| D30 Retention | 25%+ | If we hit this, we have product-market fit |

| Goals Created per User | 1.5 average | Users are forward-thinking, not just tracking |

| Goal Completion Rate | 30%+ | Our IMPACT metric — did we help someone save? |

| Weekly Active Users (WAU) | 60% of registered | More realistic than DAU for finance apps |

| Session Duration | 1–3 minutes | Short, frequent = healthy usage. Long = confused user. |

| Organic Referral Rate | 15%+ | Validates product quality through word-of-mouth |



\### Business Metrics (Month 5+ when Premium launches)



| Metric | Target |

|--------|--------|

| Free → Premium Conversion | 3–5% |

| Monthly Recurring Revenue (MRR) | Month 5: $50–100 → Month 6: $100–200 → Month 9: $500–1,000 → Month 12: $2,000–5,000 |

| Churn Rate (Premium) | < 8% monthly |



\### Measurement Tools



\- \*\*Vercel Analytics\*\* — Page views, visitors, performance

\- \*\*Supabase Dashboard\*\* — Database metrics, auth stats

\- \*\*Custom Event Tracking\*\* — Key actions logged:

&nbsp; - `signup\_completed`

&nbsp; - `onboarding\_completed`

&nbsp; - `first\_expense\_added`

&nbsp; - `first\_income\_added`

&nbsp; - `goal\_created`

&nbsp; - `goal\_completed`

&nbsp; - `insight\_viewed`

&nbsp; - `insight\_dismissed`

&nbsp; - `streak\_milestone` (7, 14, 30 days)

&nbsp; - `premium\_upgraded` (future)

\- \*\*Weekly Manual Review\*\* — First 6 months



---



\## 16. Risk Assessment



| Risk | Severity | Likelihood | Mitigation |

|------|----------|------------|------------|

| Users quit after day 3 (typical finance app death) | HIGH | HIGH | Onboarding "aha moment" in first session. Streak gamification. Push notifications for re-engagement. |

| Manual entry is too much friction | HIGH | MEDIUM | 3-second entry flow. Quick-entry shortcuts. Smart defaults. |

| Competitor copies the idea | MEDIUM | MEDIUM | Speed of execution. Brand + community moat. Design quality as differentiator. |

| Supabase free tier runs out | MEDIUM | LOW | Free tier supports 50K rows. Optimize queries. Upgrade ($25/month) when revenue allows. |

| Team loses motivation (1hr/day) | HIGH | MEDIUM | Ship fast. Celebrate milestones. Public accountability. Early wins build momentum. |

| Data privacy breach | HIGH | LOW | RLS on all tables. No sensitive data (no bank details). HTTPS everywhere. Follow Supabase security best practices. |

| Users demand bank integration | MEDIUM | HIGH | Clearly position as "manual tracker" in V1. Acknowledge limitation. Plan for V3+. |

| Low monetization (users won't pay) | MEDIUM | MEDIUM | Don't depend on premium alone. Explore: tips content, ethical affiliate partnerships, sponsored insights. |



---



\## 17. Launch Plan



\### Phase 1: Alpha (Week 7–8 of development)



| Field | Detail |

|-------|--------|

| Who | You + Partner + 5 close friends (7 users) |

| Goal | Find critical bugs, test core flows |

| How | Share direct URL, WhatsApp group for feedback |

| Duration | 1 week |



\*\*Exit Criteria:\*\*

\- ✅ Add expense works 100%

\- ✅ Add income works 100%

\- ✅ Dashboard loads correctly

\- ✅ Goals work end-to-end

\- ✅ No data loss

\- ✅ Mobile responsive confirmed



\### Phase 2: Closed Beta (Week 9–10)



| Field | Detail |

|-------|--------|

| Who | 50 users (classmates, college groups, partner's community) |

| Goal | Validate retention + collect feedback |

| How | Google Form signup → personal invite link. Feedback form in-app. |

| Duration | 2 weeks |



\*\*Exit Criteria:\*\*

\- ✅ 30+ users active after 7 days

\- ✅ Average 3+ transactions per user

\- ✅ No critical bugs reported

\- ✅ Positive qualitative feedback

\- ✅ Net Promoter Score > 7



\### Phase 3: Public Launch (Week 11–12)



| Field | Detail |

|-------|--------|

| Who | Everyone. Open registration. |

| Goal | 500 signups in first month |



\*\*Launch Day Activities:\*\*

1\. Partner posts on YouTube community tab (130K subscribers)

2\. Post on r/Nepal, r/SideProject, r/webdev

3\. Instagram/TikTok launch reel

4\. Facebook: Nepali tech groups, student groups

5\. Personal WhatsApp/status blast

6\. Product Hunt submission



\*\*Week 1–2 — Sustain:\*\*

\- Daily social media content (partner handles)

&nbsp; - "Day 1: 100 users tracking their money"

&nbsp; - "Most common expense category so far: Food 🍔"

&nbsp; - User testimonial screenshots (with permission)

&nbsp; - Quick tip reels

\- Respond to EVERY user feedback personally

\- Fix bugs same-day



\*\*Week 3–4 — Grow:\*\*

\- "30-Day Money Challenge" campaign — "Track everything for 30 days. See what happens."

\- Reach out to finance influencers

\- College ambassador program — "Be Niurow's campus rep → free premium forever"

\- Submit to startup directories: BetaList, AlternativeTo, There's An App For That



\### Launch Channels (Priority Order)



| Priority | Channel | Why |

|----------|---------|-----|

| 1 | Partner's YouTube community (130K) | Highest reach |

| 2 | Facebook groups (Nepal + global) | Highest engagement |

| 3 | TikTok/Instagram Reels | Viral potential |

| 4 | Reddit | Tech-savvy early adopters |

| 5 | WhatsApp/Telegram | Personal network |

| 6 | Twitter/X | Build in public narrative |

| 7 | Product Hunt | Global tech audience |



---



\## 18. Appendix



\### A. Currency Support (V1 Priority List)



All currencies are display-only. User selects one during onboarding.



| Code | Symbol | Name | Decimals |

|------|--------|------|----------|

| USD | $ | US Dollar | 2 |

| NPR | Rs. | Nepali Rupee | 2 |

| INR | ₹ | Indian Rupee | 2 |

| PHP | ₱ | Philippine Peso | 2 |

| EUR | € | Euro | 2 |

| GBP | £ | British Pound | 2 |

| NGN | ₦ | Nigerian Naira | 2 |

| BDT | ৳ | Bangladeshi Taka | 2 |

| LKR | Rs. | Sri Lankan Rupee | 2 |

| PKR | Rs. | Pakistani Rupee | 2 |

| IDR | Rp | Indonesian Rupiah | 0 |

| JPY | ¥ | Japanese Yen | 0 |

| KRW | ₩ | Korean Won | 0 |

| BRL | R$ | Brazilian Real | 2 |

| MXN | $ | Mexican Peso | 2 |

| KES | KSh | Kenyan Shilling | 2 |

| GHS | GH₵ | Ghanaian Cedi | 2 |

| ZAR | R | South African Rand | 2 |

| AUD | A$ | Australian Dollar | 2 |

| CAD | C$ | Canadian Dollar | 2 |



> \*\*Auto-detection:\*\* Use browser locale to suggest default currency. User can always change.



---



\### B. Notification Copy (Re-engagement)



| Trigger | Message |

|---------|---------|

| Day 1 (signed up, no transaction) | "Welcome to your new path! 🚀 Log your first expense — it takes 3 seconds" |

| Day 3 (no activity) | "Quick check-in: spent anything today? A 3-second log keeps you on track 📊" |

| Day 7 (no activity) | "Your money didn't stop moving this week. 2-minute catch-up? Your future self will thank you 💪" |

| Day 14 (no activity) | "We miss you! Your financial journey is paused. One tap to restart → \[Open Niurow]" |

| Day 30 (no activity) | "It's been a month. No judgment — just a fresh start whenever you're ready. We'll be here. 🌱" |



\*\*Streak Milestones:\*\*



| Streak | Message |

|--------|---------|

| 3 days | "3 days in! 🔥 Small steps, big changes" |

| 7 days | "1 WEEK STREAK! 🔥🔥 You're building a habit" |

| 14 days | "2 weeks! Most people quit by now. Not you. 🌟" |

| 30 days | "30 DAYS! 🏆 You're officially money-aware" |

| 60 days | "60 days! You're in the top 1% of users 🦄" |

| 100 days | "💯 DAYS! Legend status unlocked" |



---



\### C. Accessibility Requirements



\*\*WCAG 2.1 AA Compliance:\*\*



\- ✅ Color contrast ratio ≥ 4.5:1 (normal text)

\- ✅ Color contrast ratio ≥ 3:1 (large text)

\- ✅ All interactive elements keyboard accessible

\- ✅ Focus indicators visible

\- ✅ All images/icons have alt text / aria-labels

\- ✅ Form inputs have associated labels

\- ✅ Error messages are descriptive

\- ✅ Touch targets ≥ 44×44px

\- ✅ No information conveyed by color alone (use icons + color)

\- ✅ Screen reader compatible

\- ✅ Reduced motion respected (`@media prefers-reduced-motion`)



---



\### D. Performance Budgets



| Metric | Target |

|--------|--------|

| First Paint | < 1.5s |

| Time to Interactive | < 3.0s |

| Bundle Size (gzipped) | < 200KB |

| Lighthouse Score | > 90 (all categories) |

| API Response (p95) | < 500ms |

| Page Transition | < 300ms |

| Add Expense (optimistic UI) | < 100ms |



---



\### E. Branding Direction



| Element | Direction |

|---------|-----------|

| \*\*Name\*\* | Niurow (New Path) |

| \*\*Tagline\*\* | "Your New Path to Financial Freedom" |

| \*\*Vibe\*\* | Modern, Clean, Trustworthy, Youthful |

| \*\*Primary Color\*\* | Deep Teal / Emerald Green (money/growth) |

| \*\*Secondary Color\*\* | Soft White / Light Gray |

| \*\*Accent Color\*\* | Gold / Amber (premium feel) |

| \*\*Dark Mode\*\* | Deep Navy / Charcoal |

| \*\*Heading Font\*\* | Bold geometric sans-serif (Inter / Plus Jakarta Sans) |

| \*\*Body Font\*\* | Clean readable (Inter) |

| \*\*Logo\*\* | "N" lettermark with forward arrow/path motif. Minimal and scalable. Works in dark and light mode. |

| \*\*Voice/Tone\*\* | Friendly, not corporate. Encouraging, not shaming. Feels like a smart friend, not a bank. |



\*\*Examples of tone:\*\*

\- ✅ "Bro, you spent $200 on delivery this month 😅"

\- ✅ "Tough week? Let's make next week better together"

\- ❌ "WARNING: You have exceeded your budget allocation"

\- ❌ "Your financial behavior requires immediate attention"



---



\## Document Sign-Off



| Field | Detail |

|-------|--------|

| Document | Niurow Finance — PRD V1.0 |

| Status | ✅ Approved for Development |

| Product | Niurow Finance (Web App — PWA) |

| Company | Niurow ("New Path") |

| Market | Global (South Asia priority) |

| Development Start | Upon approval |

| Alpha Target | Week 7 |

| Beta Target | Week 9 |

| Public Launch | Week 11–12 |

| Estimated Effort | ~150–180 hours (1 hr/day × 2 people) |



> \*\*This document is a living document.\*\* Update as decisions are made during development.



---



> \*"A new path begins with a single step. This document is that step."\*

>

> — \*\*Niurow, 2025\*\*

