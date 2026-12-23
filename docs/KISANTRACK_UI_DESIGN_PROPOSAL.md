# KisanTrack UI Design Proposal — AgriTech Command Center

## Design intent
Build a distinct, premium livestock intelligence product: a blend of modern AgriTech and AI mission-control visuals. Avoid generic blue/white SaaS styling. Keep the experience practical, accessible, bilingual-friendly, and usable on low-end phones.

## Visual direction
- **Core palette:** near-black forest `#101710`, layered pine `#182319` / `#202D20`, vivid chartreuse `#B7F34A`, warm ivory `#F4F7EC`, muted sage `#A7B29E`.
- **Semantic colors:** amber `#F3B85A` for attention, restrained coral/red for critical, mint for healthy. Never use color alone to communicate status.
- **Surface language:** low-contrast green-tinted surfaces, fine borders, selective radial highlights, restrained glass only where it improves layering.
- **Typography:** keep Poppins for display and Noto Sans for readable body copy; consider a variable font later only after measuring loading impact.
- **Shapes:** cards radius 16–22px; buttons and pills use consistent radii; avoid excessive pill-shaped everything.
- **Motion:** short 160–240ms transitions, subtle entrance stagger, focused scan effect on AI camera. Respect `prefers-reduced-motion`; no perpetual animations on large regions.

## Dashboard
1. Greeting/header: clear title and farm context, one primary action.
2. KPI strip: Total herd, healthy, needs attention, critical. Values must come from actual app data; remove hard-coded “98.2% accuracy”, “42ms latency”, “uplink active”, or “stable” claims unless measured.
3. Health index: circular score with understandable explanation and no misleading “live” label when data is stale.
4. Telemetry: chart with useful axis labels, range selection, empty/loading/error states and responsive sizing.
5. Herd status: animal cards emphasize identity, species, current status and direct profile action.
6. Alerts: visible priority with clear next step; ticker should not overwhelm or animate continuously.
7. AI screening: standout chartreuse-accented action with preview, progress, confidence and cautious interpretation.

## Shared application components
- Navigation: active item has a clear indicator; compact spacing and consistent icons; mobile bottom nav has safe-area padding.
- Buttons: primary chartreuse, secondary subtle surface, destructive semantic; consistent hover/focus/disabled/loading states.
- Cards: shared padding, border, shadow and heading treatment; avoid every card having a different glow.
- Status badges: Healthy / Attention / Critical / Unknown, with text plus icon.
- Forms: visible labels, helpful validation, accessible focus ring, touch target >=44px.
- Modals: clear heading, close button with accessible label, mobile full-height or near-full-width presentation.
- Notifications: concise toasts; alerts remain available in their dedicated page.

## Page-by-page redesign plan
- **Landing:** cinematic dusk farm imagery/abstract terrain, large confident typography, one CTA, feature sections with product screenshots; avoid excessive decorative fireflies.
- **Dashboard:** command-center layout described above.
- **Herd / profiles:** searchable animal grid, filter chips, clean profile details, health history.
- **Vitals:** clear metric cards and charts with units, timestamps, data freshness, thresholds and empty states.
- **AI Camera:** immersive capture panel, scanning overlay, transparent process status and careful result framing.
- **Alerts:** priority-based inbox, filter, resolution actions and clear detail.
- **Analytics:** chart-first narrative with date range and export actions.
- **Inventory:** practical stock table/cards, low-stock indicator and quick adjustment actions.
- **Veterinary:** chronological care timeline, visit/follow-up dates and prominent due items.
- **Uploads:** guided dropzone, file validation feedback and processing progress.
- **Profile / Settings:** quiet, structured forms; keep privacy and account actions easy to locate.

## Responsive behavior
- Desktop (>1200px): comfortable main content width, sidebar, KPI grid and two-column dashboard.
- Tablet (768–1200px): collapse sidebar, 2-column KPI cards, stack complex chart panels.
- Mobile (<768px): compact header, single-column or 2-column KPI grid depending width, full-width actions, chart overflow prevention, bottom nav with safe-area inset.
- Verify at 360, 390, 430, 768, 1024 and 1440px. Touch targets >=44px.

## Accessibility and quality bar
- Maintain WCAG AA contrast for body text and important controls.
- Keyboard focus visible; semantic landmarks and headings.
- Honor `prefers-reduced-motion`.
- Keep bilingual labels legible rather than tiny secondary text.
- Show honest loading, no-data, error and stale-data states.
- Avoid fake sample metrics in production UI.
- Do not alter Firebase/auth/data flows as part of a visual-only pass.

## Suggested implementation sequence
1. Shared design tokens + dashboard CSS reference pass.
2. Dashboard markup polish and truthful microcopy.
3. Shared nav, button, modal and form component pass.
4. Herd, camera and alerts pages (high visibility).
5. Vitals, analytics, inventory, veterinary, uploads, profile and settings.
6. Responsive, accessibility and visual regression pass.

## Initial dashboard reference implementation
This proposal is documentation first. The first visual pass should be scoped to shared styling and dashboard only, then reviewed before broad rollout.

## Visual implementation acceptance checklist
- [ ] Shared token names are documented and reused rather than introducing page-specific color values.
- [ ] Focus-visible rings are apparent against the dark surfaces.
- [ ] Reduced-motion users do not receive looping decorative animation.
- [ ] Dashboard panels collapse cleanly at tablet/mobile breakpoints.
- [ ] Empty and loading states do not imply live sensor connectivity.
- [ ] Contrast, keyboard navigation, and touch target sizes are reviewed manually.
- [ ] Existing authentication, Firestore, and AI capture behavior remains unchanged.
