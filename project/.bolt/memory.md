# Project memory

## Product intent & audience

- App imported from GitHub (`hic7am9/40`): apartment management & booking system.
- Core features: welcome/lock screen, login & signup, dashboard, booking calendar (add/extend/edit bookings), workers & technicians pages, work schedule, cleaning reports, monthly & daily reports with PDF export, multi-language support, dark/light theme.
- Backend: Supabase (incl. edge functions); frontend: Vite + React + TypeScript.
- Host/owner model: owners invite "hosts" (مضيفين) and cleaning workers via invitation links; invitees get access to the owner's team data (apartments, bookings).
- Audience: property/apartment managers and their invited hosts/staff.

## Brand personality & voice

- Operational, practical tool — efficiency and clarity focused.
- User communicates in Arabic; app has multi-language (i18n) support; all new UI strings (alerts, flows, emails) must be localized.

## Visual design & UX direction

- Lock/welcome screen as entry gate before authentication.
- Calendar-centric UX for bookings (view, add, extend, edit).
- Dark/light theme toggle available.
- Standard dashboard-style responsive layout assumed.
- Auth screens use inline colored alert banners (e.g. green success banner) for invitation context; invitation emails use official styled layout with a green "قبول الدعوة" CTA button.
- Fallback UX pattern: on failure, keep the invite link copyable for manual sending.

## Decisions, constraints & rationale

- Full project copied from GitHub repo; dependencies installed; build verified with no errors.
- Supabase edge functions for external calendar export/sync (iCal) deployed and live.
- Host invitation flow fixed (DB + UI): links show a banner on signup/login ("invited as host" with email pre-filled); already-registered users auto-accept invites after login, linking membership to owner's team.
- Invitation validity handled explicitly (used/expired links show a message, no silent failure). Invite info endpoint returns only email/role.
- Email invitations now automated: adding a team member (host or cleaning worker) or creating an invite link triggers Supabase's built-in invite email ("دعوة للانضمام") via a rewritten edge function; success/failure toast shown, link remains available on failure.
- Constraint: Supabase built-in email has an hourly rate limit — acceptable for testing; manual link copy is the fallback; external SMTP noted as future option if limits are hit.

## Open questions & assumptions

- Supabase credentials/config assumed already wired in the imported code.
- Exact default UI language (Arabic?) not yet confirmed.
- Deployment target/hosting for the frontend not yet discussed.
- Whether hosts need granular permissions beyond "host" not yet raised.
- Whether custom SMTP will be needed for production-scale invitation emails.