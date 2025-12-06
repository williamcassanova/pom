# Design Guidelines: Psychology of Money by Liam

## Design Approach
**Hybrid Approach**: Combining fintech clarity (Revolut, Mint) with warm mentorship personality. Modern, premium aesthetic that makes financial management feel empowering rather than intimidating.

**Core Principles**:
- Data-first dashboard with immediate financial overview
- Mentor personality integrated throughout (not siloed)
- Progress visualization that motivates action
- Premium fintech aesthetic with approachable warmth

## Typography
**Font Families** (Google Fonts):
- Primary: 'Inter' (400, 500, 600, 700) - UI, data, body
- Accent: 'Playfair Display' (700) - Hero headline, mentor messages

**Hierarchy**:
- Hero/Main: 48px bold (mobile: 32px)
- Section Headers: 32px semibold (mobile: 24px)
- Card Titles: 20px semibold
- Body/Data: 16px regular
- Labels/Captions: 14px medium
- Mentor Chat: 16px regular with personality

## Layout System
**Spacing Units**: Tailwind 4, 6, 8, 12, 16, 24 units
- Component padding: p-6 (mobile: p-4)
- Section spacing: py-12 to py-16
- Card gaps: gap-6
- Tight spacing for data: gap-4

**Grid Structure**:
- Dashboard: 3-column on desktop (lg:grid-cols-3), 1-column mobile
- Transaction list: Single column with consistent card width
- Stats cards: 2-3 columns (md:grid-cols-2 lg:grid-cols-3)

## Component Library

**Dashboard Overview**:
- Top stats bar: 3 metric cards (Total Balance, Monthly Income, Monthly Expenses) with large numbers and trend indicators
- Quick action buttons: Prominent "Add Income" and "Add Expense" CTAs
- Savings progress card: Visual progress bar (0-100M goal) with milestone markers
- Recent transactions list: Last 5-10 entries with categories

**Mentor Section** (Persistent sidebar or collapsible panel):
- Chat-style interface with avatar
- Personalized tips based on spending patterns
- Action cards for saving suggestions
- Encouraging messages with data insights

**Transaction Entry Modal**:
- Large, centered overlay
- Clear form fields: Amount (large input), Category (dropdown), Date (picker), Description
- Dual CTAs: "Add Income" (success) vs "Add Expense" (warning)
- Category icons for quick visual recognition

**Data Visualizations**:
- Spending breakdown: Donut chart with category percentages
- Monthly trend: Line chart showing income vs expenses
- Savings progress: Horizontal bar with gradient fill showing journey to 100M
- Use Chart.js library via CDN

**Transaction Cards**:
- Category icon (left), Description + Date (center), Amount (right, color-coded)
- Swipe actions for edit/delete on mobile
- Grouped by date headers

**Navigation**:
- Fixed top bar: Logo/title, main nav items (Dashboard, Transactions, Goals, Mentor)
- Mobile: Bottom tab bar with icons

## Interactions & Animations
**Minimal, purposeful animations**:
- Card hover: Subtle lift (translate-y-1 shadow-lg transition)
- Modal entry: Fade + scale from center
- Number counting: Animated increments for balance updates
- Progress bars: Smooth fill animations on load
- Transaction add: Success checkmark animation

**NO carousel animations, parallax, or scroll-triggered effects**

## Images

**Hero Background** (Dashboard top):
- Abstract financial growth illustration or geometric money pattern
- Subtle, not distracting - serves as backdrop for stats
- Gradient overlay to ensure text readability
- Placement: Full-width banner section behind dashboard stats (not full viewport)

**Mentor Avatar**:
- Friendly, professional illustration or icon
- Consistent presence in mentor section
- Size: 48px × 48px in chat, 64px in header

**Category Icons**:
- Use Heroicons library via CDN
- Consistent 24px size
- Categories: Food, Transport, Shopping, Bills, Salary, Investment, etc.

## Key Screens Structure

**Dashboard** (Main view):
1. Hero stats section with balance overview (py-8)
2. Quick actions row (Add Income/Expense buttons)
3. Two-column layout: Savings goal card + Mentor insights card
4. Spending breakdown chart
5. Recent transactions list

**Transactions Page**:
1. Filter/search bar
2. Month selector
3. Transaction list with date groupings
4. Floating "Add Transaction" button

**Goals/Mentor Page**:
1. 0-100M savings roadmap visualization
2. Milestone cards with checkpoints (10M, 25M, 50M, etc.)
3. Mentor advice panel with personalized tips
4. Monthly financial report summary

## Forms & Inputs
- Large, accessible input fields (min-height: 48px)
- Clear labels above inputs
- Category selection: Visual grid of icon buttons
- Date picker: Native HTML5 date input with fallback
- Amount input: Large, prominent with currency symbol (Rp)
- Validation: Inline error messages in warning color

## Accessibility
- Consistent focus states on all interactive elements
- ARIA labels for icon-only buttons
- Keyboard navigation for modal/form flows
- High contrast text on all backgrounds
- Touch targets minimum 44px × 44px

**Critical**: This is a full-featured financial dashboard. Every section should feel complete and functional from the start. Include comprehensive transaction management, robust mentor features, and complete savings planning tools - don't hold back on creating a polished, production-ready experience.