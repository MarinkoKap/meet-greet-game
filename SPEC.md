# Eurovision Autograph Hunt - Game Specification

## Project Overview

**Project Name:** Eurovision Autograph Hunt  
**Type:** Interactive HTML Collection Game  
**Core Functionality:** Players explore a virtual Eurovision venue, meeting fictional contestants from various countries and collecting their digital autographs in a personalized autograph book.  
**Target Users:** Eurovision fans, casual gamers, music enthusiasts

---

## UI/UX Specification

### Layout Structure

**Page Sections:**
1. **Header Bar** - Game title, current score/autograph count, navigation
2. **Main Stage Area** - Interactive venue floor where representatives appear
3. **Side Panel** - Autograph book showing collected signatures
4. **Representative Cards** - Clickable character cards that reveal representatives
5. **Modal Dialog** - Meeting interaction with representative

**Grid/Flex Layout:**
- Main container: CSS Grid with 3 columns (sidebar 280px | main stage 1fr | autograph book 300px)
- Responsive: Single column on mobile (<768px)

**Responsive Breakpoints:**
- Desktop: >1024px (full 3-column layout)
- Tablet: 768px-1024px (2-column, autograph book toggle)
- Mobile: <768px (single column, bottom sheet for autographs)

### Visual Design

**Color Palette:**
- Background Deep: `#0a0a1a` (midnight blue-black)
- Stage Floor: `#1a1a2e` (dark purple-blue)
- Primary Gold: `#ffd700` (Eurovision gold)
- Secondary Pink: `#ff69b4` (hot pink)
- Accent Cyan: `#00ffff` (electric cyan)
- Accent Purple: `#9b59b6` (royal purple)
- Text Light: `#ffffff`
- Text Muted: `#b0b0c0`
- Success Green: `#2ecc71`
- Card Background: `#16213e`

**Typography:**
- Display Font: "Righteous" (Google Fonts) - headings, titles
- Body Font: "Quicksand" (Google Fonts) - body text, UI elements
- Heading Sizes: H1: 48px, H2: 32px, H3: 24px
- Body Size: 16px
- Small Text: 14px

**Spacing System:**
- Base unit: 8px
- Margins: 16px, 24px, 32px
- Padding: 12px, 16px, 24px
- Border radius: 8px (cards), 16px (modals), 50% (avatars)

**Visual Effects:**
- Stage spotlight effect: Radial gradients with animated opacity
- Star particles: CSS keyframe animations floating upward
- Card hover: Scale 1.05 with glow shadow
- Autograph collection: Sparkle burst animation on collection
- Neon text glow on titles: text-shadow with cyan/pink/gold
- Disco ball effect: Rotating gradient overlay

### Components

**1. Header Bar**
- Logo/title with animated gradient text
- Autograph counter badge (gold circle with number)
- "Collections Complete" progress indicator

**2. Stage Area**
- Grid of clickable "zones" (6 zones representing different areas of venue)
- Each zone pulses with soft glow when representative is nearby
- Spotlight effects sweep across stage
- Background: Animated disco floor pattern

**3. Representative Cards (in zones)**
- 80x100px cards with country flag accent
- Avatar silhouette with country colors
- Name and song title
- "Meet" button appears on hover
- States: available, met (grayed with checkmark), new (sparkle)

**4. Autograph Book Panel**
- Book-style container with leather texture gradient
- Pages flip animation on new autograph
- Each autograph: signature image + name + country + song + date
- Empty slots show dotted outline
- Collection progress bar at top

**5. Meeting Modal**
- Full-screen overlay with blur backdrop
- Representative portrait (larger)
- Dialogue/bio text
- "Get Autograph" button (primary CTA)
- "Skip" button (secondary)
- Social media share option after collection

**6. Representative Types (8 fictional characters)**
- Aurora (Norway) - EDM pop, ethereal
- Marco (Italy) - Opera rock, dramatic
- Yuki (Japan) - J-pop, energetic
- Dimitri (Russia) - Ballad, emotional
- Carmen (Spain) - Flamenco pop, fiery
- Lars (Sweden) - Eurodance, upbeat
- Zoe (Ireland) - Celtic folk, whimsical
- Karim (Morocco) - Arabic fusion, exotic

---

## Functionality Specification

### Core Features

**1. Venue Exploration**
- 6 clickable zones on stage floor
- Each zone contains 1-2 representatives
- Hovering zone shows representative preview tooltip
- Clicking zone opens representative card

**2. Representative Interaction**
- Click "Meet" to initiate meeting
- Modal displays representative bio, song info
- Unique greeting for each character
- "Get Autograph" button triggers collection

**3. Autograph Collection**
- Clicking "Get Autograph" adds to autograph book
- Unique signature generated (stylized name in character's style)
- Collection sound effect (optional, muted by default)
- Sparkle animation on success
- Counter increments

**4. Progress Tracking**
- Total: 8 representatives to meet
- Progress bar shows completion percentage
- "Congratulations" message at 100%
- Local storage saves progress

**5. Autograph Book**
- Displays all collected autographs
- Each page shows: signature, name, country flag, song title, "met" date
- Flip through pages if many collected
- Share button generates shareable summary

### User Interactions and Flows

**Main Flow:**
1. Player lands on game → sees animated stage with pulsing zones
2. Hovers over zone → sees representative preview
3. Clicks zone → representative card expands
4. Clicks "Meet" → modal opens with character dialogue
5. Clicks "Get Autograph" → autograph collected, celebration animation
6. Modal closes → autograph book updates
7. Repeat until all 8 collected

**Edge Cases:**
- Clicking already-met representative: Shows "Already met!" toast, allows re-meeting without collecting duplicate
- Mobile touch: Tap replaces hover states
- Local storage unavailable: Game works but progress doesn't persist

---

## Acceptance Criteria

### Visual Checkpoints
- [ ] Stage area displays with disco floor effect and spotlight animations
- [ ] 6 zones visible and interactive with hover states
- [ ] Representative cards show country colors and flags
- [ ] Autograph book panel styled like a leather book
- [ ] Modal appears with blur backdrop and character details
- [ ] Sparkle animation plays on autograph collection
- [ ] All text uses Righteous/Quicksand fonts
- [ ] Color scheme matches specification (gold, pink, cyan accents on dark background)

### Functional Checkpoints
- [ ] All 8 representatives are accessible through zones
- [ ] Clicking "Get Autograph" adds to collection
- [ ] Counter updates correctly
- [ ] Progress bar reflects collected count
- [ ] Game is playable on mobile (touch events work)
- [ ] Progress saves to localStorage
- [ ] Completion message shows at 8/8

### Interaction Checkpoints
- [ ] Hover effects work on all interactive elements
- [ ] Modal opens/closes smoothly
- [ ] Autograph book page flip animation works
- [ ] No console errors during gameplay
