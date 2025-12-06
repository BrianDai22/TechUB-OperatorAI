# AI Prep Coach - Kitchen OS for NYC Independents

**One-liner**: An AI-powered dashboard that synchronizes food costs, labor, and demand forecasting for small restaurants—replacing gut feeling with data intelligence.

## Problem

Small NYC restaurants suffer from "Data Asymmetry." Enterprise chains use AI to predict demand, while independent owners rely on intuition, leading to:
- **15% inventory waste** (prepping for "busy Friday" without knowing a rainstorm kills traffic)
- **Labor bleed** (overscheduling during lulls, understaffed during rushes)
- **No real-time visibility** into kitchen station performance

Owners spend mental energy on operations when they should focus on the physical work of running their restaurant.

## Success Criteria

How we know it worked:

- [ ] 4-minute class presentation delivered successfully
- [ ] Tech demo runs crash-free through the "Happy Path"
- [ ] Audience understands the 5-pillar intelligence system
- [ ] Visual storytelling conveys production-ready quality
- [ ] Professor/audience can see clear problem → solution narrative

## Constraints

- **Timeline**: 3 days until presentation
- **Tech Stack**: React + Vite + Context API + CSS Variables (no TypeScript, no backend)
- **Approach**: High-fidelity prototype ("Wizard of Oz" - looks real, simulated logic)
- **Data**: All external inputs mocked (OCR, Weather, AI responses = hardcoded)
- **Platform**: Web app (tablet-friendly, light mode professional aesthetic)

## Live Demo Requirements

**This demo must be executable LIVE in front of an audience:**

- **Zero Network Dependencies**: Works offline, no API calls, all assets local
- **Predictable Behavior**: Same result every click, no randomness, fixed timings
- **Crash-Proof Navigation**: Large click targets, clear feedback, no dead ends
- **Rehearsable Flow**: Reset mechanism, scenario toggle, consistent state each run
- **Projector-Ready**: Readable from back of room, light theme (high contrast), no scroll required

## Demo Narrative: "The Viral Surge"

**Scene**: 10 AM Thursday. Your birria tacos went viral on TikTok (50K views). Surge incoming.

1. **Morning Briefing** (15 sec)
   - Alert: "Social Surge Detected - +50K TikTok views"
   - Forecast: "Expected orders: 3x normal"
   - Expiring: "8lbs Salmon - use by tomorrow"

2. **Smart Prep** (15 sec)
   - Auto-adjusted prep list: "40 → 150 taco shells"
   - AI-generated "Salmon Special" to move expiring stock

3. **Live Service - Station Tracker** (20 sec)
   - Real-time ticket flow, stations color-coded by performance
   - Grill turns YELLOW: "Averaging 12 min/ticket (target: 8 min)"
   - Alert: "Recommend: Send Prep Cook to Grill"
   - Manager taps "Reassign" → GREEN

4. **End of Night Analytics** (15 sec)
   - "312 orders handled (3.1x normal)"
   - "Slowest station: Grill - resolved 7:42 PM"
   - "Waste prevented: $80 (Salmon Special sold out)"
   - "Labor efficiency: 94%"

## The 5-Pillar Intelligence System

1. **Multimodal Demand Forecasting**: Sales + Weather + Events + Social → hourly predictions
2. **Smart Prep Scheduling**: Forecast → dynamic "Cut List" adjustments
3. **Expiration & Waste Prevention**: Flag ingredients expiring <72 hours
4. **Surplus Special Engine**: AI generates recipe + marketing for at-risk inventory
5. **Station Tracker (VisionGuard)**: Real-time station performance + end-of-day analytics

## Out of Scope

What we're NOT building for this demo:

- Real backend/API connections
- Live OCR or camera processing
- Actual OpenAI API calls (all AI responses hardcoded)
- Real weather/events API integration
- User authentication
- Data persistence
- Mobile-native features

## Development Protocol

**Before any coding:**
- Query Context7 (`mcp__context7__get-library-docs`) for React/Vite/Router patterns

**For UI components:**
- Use `frontend-design` skill for clean, professional light-mode aesthetic (greenhouse dashboard inspiration)

**For feature implementation:**
- Use `/feature-dev:feature-dev` slash command

**After coding chunks:**
- Use `code-reviewer` agent via Task tool

**Track progress:**
- Use `TodoWrite` throughout implementation

## Design Inspiration

**Reference: Greenhouse Monitoring Dashboard**

Key design elements to adopt:
- **Layout**: 3-column (left metrics | center hero | right analytics)
- **Cards**: White with subtle shadows, rounded corners, expand icons (↗)
- **Metrics**: Large bold numbers with small gray labels
- **Colors**: Soft gray background (#F5F5F5), white cards, green accents, red/orange alerts
- **Status**: Color-coded (green=good, yellow=warning, red=critical)
- **Progress**: Gradient-filled bars, dot-based timelines
- **Typography**: Clean sans-serif, high contrast

## Context7 Library References

| Technology | Library ID | Topic |
|------------|------------|-------|
| React | `/facebook/react` | Context API, useState, useEffect |
| Vite | `/vitejs/vite` | Project setup, dev server |
| React Router | `/websites/reactrouter` | BrowserRouter, routing |

## Available Agents & Skills

**Skills:**
- `frontend-design:frontend-design` - Distinctive UI design
- `taches-cc-resources:debug-like-expert` - Deep debugging

**Agents:**
- `codebase-locator` - Find files fast
- `codebase-pattern-finder` - Find similar implementations
- `feature-dev:code-architect` - Design features
- `feature-dev:code-reviewer` - Review code quality
