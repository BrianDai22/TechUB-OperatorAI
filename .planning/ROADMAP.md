# Roadmap: AI Prep Coach

## Overview

Build a high-fidelity demo of the "Kitchen OS" in 3 days for a 4-minute class presentation. The tech demo (~60-90 sec) follows a narrative arc: Morning Briefing → Smart Prep → Live Service → Analytics. Every phase delivers one demo screen, culminating in a crash-proof, live-demo-ready application.

## Live Demo Requirements

**These requirements apply to ALL phases:**

### Zero Network Dependencies
- [ ] No API calls (all data hardcoded in JSON/JS)
- [ ] No external fonts (bundle locally or use system fonts)
- [ ] No CDN assets (all images/icons local)
- [ ] Works offline / airplane mode

### Predictable Behavior
- [ ] Same result every click (deterministic)
- [ ] Hardcoded "AI responses" (no randomness)
- [ ] Fixed timings on animations (no variable delays)
- [ ] No loading states that could hang

### Crash-Proof Navigation
- [ ] Large click targets (touch-friendly)
- [ ] Clear visual feedback on every action
- [ ] No dead ends (always a path forward)
- [ ] No form validation that could block demo flow

### Rehearsable Flow
- [ ] "Reset" mechanism to restart demo from beginning
- [ ] Scenario toggle (Normal → Surge Mode) in header
- [ ] Consistent state on each run
- [ ] Demo can be paused/resumed at any screen

### Stress-Tested
- [ ] Works on projector resolution
- [ ] Readable from back of classroom
- [ ] Light theme with high contrast (greenhouse dashboard style)
- [ ] No scroll required during demo (everything visible)

---

## Phases

- [ ] **Phase 1: Foundation** - Project bootstrap with dark kitchen theme and routing
- [ ] **Phase 2: Morning Briefing** - "What's happening today" - alerts and forecast
- [ ] **Phase 3: Smart Prep** - "What to do about it" - dynamic prep list and AI special
- [ ] **Phase 4: Live Service** - "Real-time execution" - station tracker (THE SHOWSTOPPER)
- [ ] **Phase 5: Analytics + Polish** - "Proof it worked" + demo polish

---

## Phase Details

### Phase 1: Foundation
**Goal**: Runnable React app with clean light-mode aesthetic (greenhouse dashboard style), routing, and mock data structure
**Depends on**: Nothing (first phase)
**Day**: 1 (Morning)

Plans:
- [ ] **01-01: Project Bootstrap**
  - Vite + React scaffold
  - React Router setup (5 routes: Dashboard, Briefing, Prep, Service, Analytics)
  - Context API for global state (scenario mode, current time simulation)
  - Mock data structure (inventory, prep list, stations, tickets)

- [ ] **01-02: Light Theme + App Shell**
  - CSS variables for light professional palette (soft grays, white cards, green accents)
  - Typography setup (clean sans-serif, large metrics)
  - App layout: 3-column (left metrics | center hero | right analytics)
  - Scenario toggle in header (Normal ↔ Surge Mode)
  - Demo reset button (hidden, keyboard shortcut)

**Live Demo Checkpoint:**
- App runs locally without errors
- Can navigate between all 5 views
- Light theme with card-based layout looks professional
- Scenario toggle switches global state

---

### Phase 2: Morning Briefing
**Goal**: First demo screen - "What's happening today"
**Depends on**: Phase 1
**Day**: 1 (Afternoon)

Plans:
- [ ] **02-01: Viral Surge Alert + Forecast Widget**
  - Hero alert card: "🔥 Social Surge Detected - +50K TikTok views"
  - Demand forecast widget showing 3x multiplier
  - Visual urgency (pulsing, color-coded)
  - Responds to scenario toggle (hidden in Normal mode)

- [ ] **02-02: Expiring Inventory Panel**
  - Inventory list with expiration badges
  - Salmon highlighted as critical (expires tomorrow)
  - "8lbs Salmon - use or lose by Friday"
  - Visual hierarchy: critical → warning → ok

**Live Demo Checkpoint:**
- Briefing view shows viral alert + forecast
- Expiring inventory clearly visible
- Scenario toggle shows/hides surge alert
- All text readable from back of room

---

### Phase 3: Smart Prep
**Goal**: Second demo screen - "What to do about it"
**Depends on**: Phase 2
**Day**: 2 (Morning)

Plans:
- [ ] **03-01: Dynamic Prep List**
  - Prep items with normal quantities
  - Surge mode shows adjusted quantities (40 → 150 taco shells)
  - Visual diff: "Normal: 40 → Surge: 150" with arrow
  - Categories: Proteins, Produce, Prep Items
  - Checkboxes for completed items (visual only)

- [ ] **03-02: AI-Generated Salmon Special Card**
  - "Surplus Special" card with salmon recipe
  - Generated recipe: "Citrus-Cured Salmon Tartare"
  - Suggested price: "$18"
  - Marketing copy for Instagram
  - "Copy to Clipboard" button (visual feedback only)

**Live Demo Checkpoint:**
- Prep list adjusts based on scenario toggle
- Salmon Special card looks AI-generated but is hardcoded
- Clear visual story: "Here's how to use the expiring salmon"

---

### Phase 4: Live Service ⭐ THE SHOWSTOPPER
**Goal**: Third demo screen - Real-time station tracking with alerts
**Depends on**: Phase 3
**Day**: 2 (Afternoon + Evening)

Plans:
- [ ] **04-01: Station Tracker Grid**
  - 3-4 station zones: Prep, Grill, Assembly, (Expo)
  - Color-coded status: GREEN (on track), YELLOW (falling behind), RED (bottleneck)
  - Each zone shows: Station name, current ticket count, avg time
  - Clean grid layout, high contrast for visibility

- [ ] **04-02: Ticket Flow + Timing Simulation**
  - Ticket queue display (order numbers flowing through)
  - Real-time clock simulation (advances automatically or on button)
  - "Optimal time" vs "Actual time" per station
  - Grill station drifts to YELLOW over ~4 seconds
  - Visual tension builds

- [ ] **04-03: Alert System + Reassign Action**
  - Alert panel slides in when station hits YELLOW/RED
  - "⚠️ Grill averaging 12 min/ticket (target: 8 min)"
  - Recommendation: "Send Prep Cook to assist Grill"
  - Big "REASSIGN" button
  - On click: Grill transitions to GREEN, success confirmation
  - Satisfying animation on resolution

**Live Demo Checkpoint:**
- Station tracker shows real-time feel
- Timing simulation is smooth and predictable
- Alert → Action → Resolution flow is satisfying
- This is the moment that sells the product

---

### Phase 5: Analytics + Polish
**Goal**: Fourth demo screen + final demo readiness
**Depends on**: Phase 4
**Day**: 3

Plans:
- [ ] **05-01: End of Night Summary Dashboard**
  - Key metrics cards:
    - "312 orders handled (3.1x normal)"
    - "Slowest station: Grill - resolved 7:42 PM"
    - "Waste prevented: $80 (Salmon Special sold out)"
    - "Labor efficiency: 94%"
  - Visual: metrics feel like a "win" screen
  - Optional: small chart/graph for visual interest

- [ ] **05-02: Demo Polish + Final Touches**
  - Smooth transitions between views
  - Demo flow timing refinement
  - Keyboard shortcuts for presenter control
  - "Reset Demo" function (hidden)
  - Test on projector resolution
  - Final styling pass (shadows, spacing, polish)
  - Remove any console errors/warnings

**Live Demo Checkpoint:**
- Full demo flow runs without any hitches
- Timing feels natural for narration
- Presenter can control pace
- Looks production-ready to audience

---

## Progress

| Phase | Plans | Status | Day |
|-------|-------|--------|-----|
| 1. Foundation | 0/2 | Not started | Day 1 AM |
| 2. Morning Briefing | 0/2 | Not started | Day 1 PM |
| 3. Smart Prep | 0/2 | Not started | Day 2 AM |
| 4. Live Service | 0/3 | Not started | Day 2 PM |
| 5. Analytics + Polish | 0/2 | Not started | Day 3 |

---

## Demo Script Alignment

| Demo Moment | Phase | Screen | Duration |
|-------------|-------|--------|----------|
| "It's 10 AM Thursday..." | Phase 2 | Morning Briefing | 15 sec |
| "The system recommends..." | Phase 3 | Smart Prep | 15 sec |
| "During service, we track..." | Phase 4 | Live Service | 20 sec |
| "At end of night..." | Phase 5 | Analytics | 15 sec |

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Phase 4 takes too long | Day 3 buffer; can simplify animations |
| Projector color issues | Test light theme early; high contrast design |
| Demo flow feels rushed | Build "pause points" into each screen |
| Nervous clicking breaks flow | Large buttons, forgiving UX |
| Laptop issues | Export as static build, have backup on USB |

---

## Development Protocol (All Phases)

**Before coding each plan:**
```
1. Query Context7 for React/Vite/Router patterns
2. Review mock data structure needs
3. Consider live demo requirements above
```

**For UI components:**
```
Use frontend-design skill for clean light-mode aesthetic (greenhouse dashboard inspiration)
- Soft gray background, white cards, green accents
- Large metric numbers with small labels
- Card-based layout with subtle shadows
- 3-column responsive layout
- Color-coded status (green/yellow/red)
```

**After each plan:**
```
1. Test on projector resolution (1920x1080 or 1280x720)
2. Run through demo flow
3. Check scenario toggle behavior
4. Verify no console errors
```
