# AEther 0.1.1 — Preview

## Included
- Language preference: automatic, Ukrainian, Russian, English.
- Saved per-account language and mascot preferences through backend API.
- Mascot customization: color, glow toggle, crown, halo, visor, or antenna accent.
- Admin user list gains email search; existing Free/Premium selector remains.
- Chat requests pass the selected language to the AI backend.
- Backend preference storage uses a dedicated table and does not alter existing users or invitations.

## Important status
- The frontend release is merged into GitHub Pages main. Render backend production is still separate and has not been updated.
- The backend preference API and AI language prompt are in the matching backend branch.
- The matching backend 0.1.1 branch has not yet been deployed or tested against the live database/provider.
- The language switch currently translates the main navigation and personalization/settings area; full translation of every screen is still pending.
- AI-powered admin plan changes are not included yet. Plan changes remain controlled through the owner-only admin panel.
- Payment processing is not included.
