# CyberTaxi Project Plan (Version One)

**Authors:** Kevin-Dean  
**Version:** 1.0, July 24, 2025  

## Overview
This plan outlines development for Version One, focusing on implementing the 14 completed chunks as a playable MVP. UI/UX centric, with small sub-chunks (one function/menu/API per). Starts with server setup (Node.js/Express/MySQL for data). File structure: src/ (frontend Vite), server/ (backend), database/ (MySQL scripts), shared/ (utils/libraries), tests/ (jest), deploy/ (scripts). PWA-ready with offline support (service workers, localStorage). Detailed with 80+ sub-chunks—implement one per iteration.

## Phase 1: Server & Database Setup
Foundational backend for UI data (e.g., bank/garages for onboarding in #14). UI centric: APIs enable dynamic frontend fetches.

- Setup Express server (server/app.js, library: express). Configure routes folder for UI APIs.
- Add JWT auth middleware (server/utils/auth-utils.js, library: jsonwebtoken). Secure UI sessions.
- Create user signup API (server/routes/auth.js, integrates #1 bank). POST /api/auth/signup for UI forms.
- Setup MySQL connection (server/models/db.js, library: mysql2). Pool for UI query scalability.
- Define user schema (database/schemas.sql, fields: bank_balance default 60000). For UI profile displays.
- Define garage schema (database/schemas.sql, fields: lease_type, demand_zone). For UI map selections.
- Define vehicle schema (database/schemas.sql, fields: delivery_timestamp). For UI order queues.
- Add basic API health (server/routes/health.js, GET /health checks MySQL). For UI debugging.
- Setup error handling middleware (server/utils/error-utils.js). For UI error feedback.
- Create query library (shared/utils/query-utils.js). e.g., getUserBalance for UI updates.

**Reasoning:** Backend supports UI data (secure APIs for PWA sync). Aligns with #1/#14. **Suggested Prompts:** Ask Backend for Express setup. Ask Database Admin for MySQL schemas.

## Phase 2: Core UI Framework
Base PWA UI with Vite (manifest, service workers), top menu, map (Leaflet). UI centric: Foundations for all interfaces.

- Setup Vite project (vite.config.js, library: vite). Add PWA plugin for service workers.
- Create manifest.json (public/manifest.json). For app icon/install UX.
- Build top menu component (src/components/top-menu/top-menu.js, with bank/score from #1). Responsive flexbox.
- Add help icon flyout (src/components/top-menu/help-flyout.js, for #14 tutorials). ARIA popover.
- Integrate Leaflet map base (src/components/map/map-component.js, library: leaflet). Lazy load for performance.
- Style global CSS (src/styles/global.css, dark/neon theme). Media queries for mobile.
- Add energy bar in top menu (src/components/top-menu/energy-bar.js, hover % from #9). Progress CSS.
- Add flyout button library (src/utils/flyout-utils.js). For expandable UX.
- Setup service workers (src/service-worker.js, library: workbox). For offline map caching.
- Add basic UX test (tests/ui-core.test.js, library: vitest). For menu responsiveness.

**Reasoning:** UI centric for PWA (responsive/offline-ready). Ties to #14 prompts/map. **Suggested Prompts:** Ask Front End for Vite setup with Leaflet. Ask Game Mechanics for energy bar logic.

## Phase 3: Onboarding & Tutorials
UI flows for signup/onboarding (#14 prompts/modals, skippable), garage map (from #5). UI centric: Frustration-free entry.

- Create signup form UI (src/components/onboarding/signup-form.js, fields: username/email). Semantic/validation.
- Add onboarding modal sequence (src/components/onboarding/onboarding-modal.js, "Lease a garage" prompt). Transitions.
- Implement garage selection map overlay (src/components/onboarding/garage-map-overlay.js, highlights demand). Leaflet layers.
- Add vehicle order flyout menu (src/components/onboarding/vehicle-order-flyout.js, prices from #2). Dropdown.
- Build delivery notification toast (src/components/onboarding/delivery-toast.js, timer from #2). Animate/dismiss.
- Add tutorial tooltip library (src/utils/tutorial-tooltip-utils.js, battery hover from #9). Event listeners.
- Implement skip/restart toggle (src/components/settings/tutorial-toggle.js, localStorage from #14). Switch.
- Add "Restart Tutorial" button (src/components/onboarding/restart-button.js, from #14). Reset flags.
- Integrate backend API for signup (shared/utils/api-utils.js, POST /auth/signup). Fetch bank.
- Test offline onboarding (tests/onboarding.test.js). Cache modals.

**Reasoning:** UI centric for start (modals/toasts from #14). PWA offline for localStorage. **Suggested Prompts:** Ask Front End for onboarding modal. Ask Backend for signup API.

## Phase 4: Fleet & Vehicle Mechanics
UI for vehicle badges/fleet list (wear/battery from #8, purchase from #2), details flyout (fare history). UI centric: Fleet UX.

- Create fleet list component (src/components/fleet/fleet-list.js, badges from #2). Grid layout.
- Add wear progress bar (src/components/fleet/wear-bar.js, modifiers from #8). Color-coded.
- Implement battery bar hover (src/components/fleet/battery-bar.js, tips from #9). Popover.
- Build vehicle details flyout (src/components/fleet/vehicle-details-flyout.js, history from #2/#4). Expandable.
- Add tire seasonal toggle (src/components/fleet/tire-toggle.js, from #8). Dropdown.
- Implement maintenance button (src/components/fleet/maintenance-button.js, costs from #8). Modal.
- Add used market list (src/components/fleet/used-market-list.js, pricing from #2). Sorted table.
- Add offline fleet library (src/utils/fleet-offline-utils.js). Cache badges.
- Integrate backend API for fleet (shared/utils/api-utils.js, GET /vehicles). Load data.
- Test fleet offline (tests/fleet.test.js). For responsiveness.

**Reasoning:** UI centric for management (badges/flyouts from #11). PWA offline for wear. **Suggested Prompts:** Ask Front End for fleet badge. Ask Game Mechanics for wear formula.

## Phase 5: Garage & Charging
UI for garage list/map (leasing from #5, chargers from #7/#9), progress bars for construction. UI centric: Base operations UX.

- Create garage selection map (src/components/garage/garage-map.js, demand toggle from #5/#13). Leaflet filters.
- Add lease form flyout (src/components/garage/lease-flyout.js, terms from #5). Form enums.
- Implement charger install UI (src/components/garage/charger-install.js, costs/times from #7). Option cards.
- Build charging progress bar (src/components/garage/charging-bar.js, rates from #9). Animated.
- Add parking spaces display (src/components/garage/parking-display.js, spaces from #5). Icon grid.
- Integrate construction timer (src/components/garage/construction-bar.js, days from #5/#7). Countdown.
- Add sell garage button (src/components/garage/sell-button.js, return from #5). Confirmation.
- Add offline garage library (src/utils/garage-offline-utils.js). Cache lease.
- Integrate backend API for garages (shared/utils/api-utils.js, GET /garages). Load options.
- Test garage offline (tests/garage.test.js). For map.

**Reasoning:** UI centric for bases (map/flyouts from #5). PWA offline for timers. **Suggested Prompts:** Ask Front End for garage map. Ask Backend for lease API.

## Phase 6: Earnings & Demand
UI for fare history/leaderboards (earnings from #4, demand heat maps from #13), rankings flyout. UI centric: Core loop UX.

- Create fare history table (src/components/earnings/fare-history-table.js, formula from #4). Collapsible.
- Add demand heat map toggle (src/components/earnings/demand-heat-toggle.js, boosts from #13). Switch.
- Build leaderboard flyout (src/components/earnings/leaderboard-flyout.js, badges from #13). Tabbed.
- Implement closest taxi indicator (src/components/earnings/closest-taxi-indicator.js, from #4/#13). Icon.
- Add event boost display (src/components/earnings/event-boost.js, +20% from #12). Badge.
- Integrate rankings list (src/components/earnings/rankings-list.js, daily/weekly from #13). Sorted.
- Add Tesla share deduction visual (src/components/earnings/tesla-share-indicator.js, from #4). Tooltip.
- Add offline earnings library (src/utils/earnings-offline-utils.js). Cache history.
- Integrate backend API for earnings (shared/utils/api-utils.js, GET /earnings). Load data.
- Test earnings offline (tests/earnings.test.js). For table.

**Reasoning:** UI centric for loop (tables/flyouts from #4/#13). PWA offline for history. **Suggested Prompts:** Ask Front End for leaderboard flyout. Ask Game Mechanics for fare formula.

## Phase 7: Profiles & Leaderboards
UI for company profile flyout (fleet/garages from #11, leaderboards from #13), expandable details. UI centric: Player tracking UX.

- Create company profile flyout (src/components/profiles/company-flyout.js, name/overview from #11). Trigger button.
- Add fleet overview list (src/components/profiles/fleet-overview.js, from #11). Accordion.
- Implement garages expandable (src/components/profiles/garages-section.js, sizes/chargers from #11). Click expand.
- Add progress tracking dashboard (src/components/profiles/progress-dashboard.js, from #11). Charts.
- Integrate leaderboards in profile (src/components/profiles/leaderboards-section.js, badges from #13). Nested tabs.
- Build username/email display (src/components/profiles/user-info.js, from #11). Editable.
- Add settings toggle for tutorials (src/components/profiles/settings-toggle.js, from #14). Switch.
- Add offline profile library (src/utils/profile-offline-utils.js). Cache data.
- Integrate backend API for profiles (shared/utils/api-utils.js, GET /profiles). Load data.
- Test profiles offline (tests/profiles.test.js). For expandable.

**Reasoning:** UI centric for tracking (flyouts/sections from #11/#13). PWA offline for profiles. **Suggested Prompts:** Ask Front End for profile flyout. Ask Database Admin for profile schema.

## Phase 8: Environmental & Staff
UI for weather/traffic overlays (from #12), staff hiring flyout (from #10). UI centric: Dynamic gameplay UX.

- Create weather forecast section (src/components/environmental/weather-forecast.js, rain/traffic/protests from #12). Card.
- Add map overlays for events (src/components/environmental/event-overlay.js, +20% wear from #12). Layer toggle.
- Build staff hiring flyout (src/components/staff/staff-hire-flyout.js, $4k/month from #10). Option cards.
- Implement cleaning/maintenance buttons (src/components/staff/maintenance-button.js, reductions from #10). Action.
- Add shift scheduling UI (src/components/staff/shift-scheduler.js, 8-12 hours from #10). Calendar.
- Integrate protest alert prompts (src/components/environmental/protest-alert.js, 5% chance from #12). Modal.
- Add API update timer (src/components/environmental/api-timer.js, 15-min Open-Meteo from #12). Countdown.
- Add offline environmental library (src/utils/environmental-offline-utils.js). Cache weather.
- Integrate backend API for environmental (shared/utils/api-utils.js, GET /environmental). Load data.
- Test environmental offline (tests/environmental.test.js). For overlay.

**Reasoning:** UI centric for gameplay (overlays/buttons from #12/#10). PWA offline for alerts. **Suggested Prompts:** Ask Front End for weather overlay. Ask Backend for Open-Meteo.

## Phase 9: Integration/Testing/Deployment
Integrate all (e.g., onboarding with fleet from #14/#2), test offline/onboarding, deploy v1. File Structure: tests/ for unit/integration (jest); deploy/ for scripts (vercel/netlify).

- Integrate onboarding with garage UI (src/integration/onboarding-garage.js, API calls). Link flows.
- Add unit tests for earnings (tests/earnings.test.js, library: jest, formulas from #4). Verify math.
- Test offline tutorials (service workers cache prompts from #14). Simulate disconnect.
- Integrate demand with map (src/integration/demand-map.js, heat toggle from #13). Dynamic updates.
- Add integration tests for delivery (tests/delivery.test.js, timers from #2). End-to-end.
- Test leaderboards UI (tests/leaderboards.test.js, badges from #13). Data load.
- Setup deployment script (deploy/vite-deploy.js, library: vercel/netlify for PWA). CI/CD.
- Final v1 smoke test (real-time sim, all chunks). Manual UX walk-through.
- Add end-to-end tests for profiles (tests/profiles.e2e.js, library: cypress, from #11). Browser simulation.
- Deploy v1 and monitor (deploy/monitor.js). Logs/analytics.

**Reasoning:** UI centric testing (UX flows), ensuring v1 MVP. PWA deployment with Vite. **Suggested Prompts:** Ask all devs for integration tests. Ask Team Coordinator for v1 synthesis.

## Footer
© 2025 CyberTaxi Team. All rights reserved.
