# PT. Transwisata Prima Aviation — E-Crew / Crew Room V2

Build 1, 26 December 2026. Adapted from the company-owned Global Aviation Crew Room source. This is an isolated development branch; the production legacy Crew Room is unchanged. No Global Aviation or legacy TWA data, credentials, menu links, or project configuration is included.

## Included
- Email/password authentication, registration pending approval, password reset, active/inactive user checks.
- Superadmin / Admin / User roles; position-based access to each menu and submenu, editable positions and ranks, branding and PWA configuration reserved to Superadmin.
- User management, role-based menu queries, mobile back confirmation, network-fresh entry and PWA.
- Standalone Firestore rules based on the Global Aviation portal. No rules deployed.
- Placeholder TWA icon, replace via Superadmin branding with official logo.

## Dedicated Firebase setup (required)
1. Create a NEW Firebase project owned by Transwisata exclusively. Do not reuse e-project-aviation or twa-ecrew.
2. Enable Email/Password Authentication and create Firestore in the intended region. Register a web app.
3. Copy the web config into config.js. Only after verifying its project ID and deploying/test-running firestore.rules on the new project set deploymentReady=true. Do not commit service-account secrets.
4. Add actual hosting origin in Authentication authorized domains. Bootstrap a trusted Superadmin in the Firebase Console: add email superadmin@crew-room.<projectId>.invalid with password selected privately by project owner; create document skyopsCrewProfiles/<auth-uid> with fields in superadmin-profile.example.json (fill email to match). No default password. This special account is recovered via Firebase administrator.
5. Host all files together over HTTPS. Do not change the live legacy main branch until separate go-live plan is approved.
6. Test Pending, Active User, Admin, Superadmin; role escalation and unauthorized reads/writes; registration/reset; position-specific menu query; logout; mobile back/PWA. For future modules, use same dedicated project, hosting origin and named app skyops-crew-sso for shared sessions, plus individual server-enforced rules. Cross-origin SSO and downstream integrations are not included in this build.

The three portal collections are skyopsCrewProfiles, skyopsCrewMenus, skyopsCrewSettings. No legacy data migration. No initial menu URLs until the intended app destinations are confirmed.
