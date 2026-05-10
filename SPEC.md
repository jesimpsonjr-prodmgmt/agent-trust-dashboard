# Agent Trust Dashboard -- Guided Demo Specification

**Version:** 1.0
**Author:** John Simpson
**Date:** 2026-05-10
**Status:** Draft

---

## 1. Objective

Transform the existing Agent Trust Dashboard from a "drop you on a running page" experience into a guided, interactive, hiring-manager-friendly demo, following the same UX pattern established by the InterchangeIQ project.

The current dashboard starts all four agents immediately and offers no context about what the visitor is looking at, why it matters, or how to interact with it. A VP of Finance or hiring manager visiting this page has about 30 seconds of patience before they leave. The redesign must earn that attention with a clear value proposition, then guide them through an interactive experience that demonstrates product thinking.

**Target audience:** Hiring managers, product leaders, and enterprise stakeholders evaluating John Simpson's portfolio.

**Success criteria:**
- Visitor understands the problem and product within 10 seconds of landing
- A guided tour walks through all key features in under 3 minutes
- The simulation does not auto-start; it launches when the visitor is ready (after the hero or tour)
- Each dashboard feature is explained in context, not in a wall of text
- Every anomaly, control, and insight tells a product story
- Runs on GitHub Pages with no backend, no build step

---

## 2. Features (Changes from Current)

### 2.1 Hero Section (NEW)

A full-width hero section above the dashboard that:
- States the problem: "Who watches the AI agents?"
- States the product: a real-time command center for governing autonomous purchasing agents
- Provides a prominent "Start Guided Tour" CTA button
- Includes a secondary "Skip to Dashboard" link for return visitors
- Shows John Simpson's role and domain context in one line

The hero replaces the current behavior of immediately showing a running dashboard with no context.

### 2.2 Guided Tour Overlay (NEW)

A step-by-step guided tour (modeled on InterchangeIQ's `GuidedTour` class) that:
- Walks through 10-12 steps covering all major features
- Uses a semi-transparent overlay with a tooltip that repositions near the target element
- Shows progress ("Step 3 of 12"), Back/Next/Skip controls
- Triggers actions at key steps (e.g., starts the simulation, selects a feed item, pauses an agent, shows an anomaly)
- Ends with a summary step and link to johnsimpson.io

**Tour step outline:**
1. **Welcome** -- What this dashboard is and why enterprises need it
2. **The Four Agents** -- Introduce the agent cards, explain what each agent does
3. **Start the Simulation** -- Actually start agents running (they were paused until now)
4. **Live Activity Feed** -- Explain the real-time stream as events appear
5. **Click an Event** -- Auto-select a feed item, show the audit trail
6. **Decision Reasoning** -- Highlight the reasoning chain in the audit detail
7. **Anomaly Detection** -- Trigger a scripted anomaly, show the flagging behavior
8. **Kill Switch** -- Pause an agent via the dashboard, explain graduated intervention
9. **Trust Scores** -- Explain how trust scores create accountability without removing autonomy
10. **Budget Guardrails** -- Point out the budget bars and threshold alerts
11. **Settings & Modes** -- Mention the three runtime modes (demo, Claude API, local LLM)
12. **Tour Complete** -- Summary of product decisions, link to portfolio

### 2.3 Tour Prompt (NEW)

A non-intrusive prompt that appears in the bottom-right corner after 1.5 seconds (for visitors who scroll past the hero). Includes a "New here? Take the guided tour" message with Start and Dismiss buttons.

### 2.4 Delayed Simulation Start (CHANGED)

Currently, all agents start ticking immediately on page load. In the new version:
- Agents start in a "ready" state (not running, not paused) on page load
- The hero and agent cards are visible but show "READY" status and zero activity
- The simulation starts when: (a) the tour reaches Step 3, or (b) the user clicks "Skip to Dashboard"
- This prevents the confusing experience of events flying by before the visitor knows what they are

### 2.5 Enhanced Agent Cards (IMPROVED)

Add a one-line description tooltip or subtitle to each agent card so visitors immediately understand what "ProcureBot Alpha" or "AdSpendBot" does. The current category label is there but too subtle.

### 2.6 Product Insight Callouts (EXISTING, keep)

The existing `pm-insight` boxes are good. Ensure they appear at key moments during the tour and in the audit detail. No changes needed to the styling.

### 2.7 Back-to-Portfolio Link (NEW)

Add a "johnsimpson.io" link in the header (matching InterchangeIQ pattern) so visitors can navigate back to the portfolio.

---

## 3. Project Structure

```
agent-trust-dashboard/
  index.html          # Single-file app (HTML + CSS + JS, same as current)
  SPEC.md
  README.md
```

Single-file architecture is maintained. All CSS and JS remain inline in `index.html`. No build step.

---

## 4. Code Style

- Same conventions as the existing codebase: vanilla JS, CSS custom properties, no framework
- Writing style: no em-dashes, no AI-phrasing. Direct, professional, payments/enterprise tone.
- Tour copy should be concise. Each step body should be 1-3 sentences max.
- ARIA labels on tour overlay, tooltip, and all interactive elements
- Keyboard navigation: Escape closes tour, arrow keys or Enter advance steps

---

## 5. Testing Strategy

- **Functional:** Tour completes all steps without errors. Simulation starts only after user action. All existing features (pause/resume, anomaly detection, audit trail, settings, notifications) continue to work.
- **Cross-browser:** Chrome, Firefox, Safari latest versions.
- **Responsive:** Tour tooltip repositions correctly on tablet and desktop. Mobile is acceptable but not optimized.
- **First impression:** A new visitor landing on the page sees the hero, not a wall of running data.

---

## 6. Boundaries

### Always Do
- Keep the guided tour as the primary first-visit interaction
- Start the simulation only after user intent (tour step or skip button)
- Explain each feature in context, during the tour, not in a separate docs page
- Maintain the existing three runtime modes and all agent logic

### Ask First
- Before adding any external dependency
- Before changing the single-file architecture
- Before adding features not in this spec

### Never Do
- Auto-start the simulation on page load (this is the core UX problem being fixed)
- Add long explanatory paragraphs to the dashboard itself (that is what the tour is for)
- Break existing functionality (anomaly detection, trust scores, budget bars, notifications, settings)
- Use em-dashes or AI-phrasing in any copy
