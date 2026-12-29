# Entra ID + Intune Lab

Cloud identity and device management lab in a Microsoft 365 Business Premium tenant: user lifecycle, device enrollment, MDM, and ticket-style admin practice.

## Environment
- Microsoft 365 Business Premium tenant (lab)
- Windows 11 Pro test VM in VMware Workstation (separate from the Active Directory lab)
- Standard test user, licensed for Business Premium, no administrator access
- Admin work from the host browser (Microsoft 365, Entra, and Intune admin centers); the VM is the managed test device only

## Verified work
1. **Test user + license** — created in the Microsoft 365 admin center, Business Premium assigned, standard user.
2. **Entra Join** — Windows 11 VM set up for work or school, joined to the tenant. Windows Hello PIN not set up (password sign-in).
3. **Join verified on device** — `whoami` → `azuread\testuser`, `dsregcmd /status` → `AzureAdJoined: YES`.
4. **MDM enrollment verified** — Settings > Accounts > Access work or school shows MDM + Entra ID connected; device listed in the Intune admin center.

## Lab packs in this repo
- **[Entra/Intune lab notes (Nov 7–8)](entra-intune-lab-nov7-8.md)** — session notes from the enrollment work.
- **[M365 Business pack — Tickets 1–4](m365-business-pack-tickets-1-4.md)** and **[Tickets 5–10](m365-business-pack-tickets-5-10.md)** — ten ticket-style admin tasks worked in the tenant.
- **[First 90 Days pack — Tickets 1–5](first-90-days-pack-tickets-1-5.md)** — onboarding-style tasks: accounts, groups, access, and device checks.

## Screenshots (redacted)
In [`screenshots/`](screenshots/): test user in the admin center, `dsregcmd` join proof, Access work or school MDM connection. Tenant domain, account addresses, device ID, and certificate thumbprint are blacked out. No passwords or credentials anywhere in this repo.

## Not claimed yet
Conditional Access, compliance policies, configuration profiles, and app deployment are next steps — not claimed until built and verified in the tenant.

## Next steps
- Conditional Access in report-only mode first (never enforce-first), admin account excluded
- Intune compliance policy + configuration profile for the test device
- Win32 app deployment in a phased rollout
