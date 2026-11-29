# M365 Business Practice Pack — Tickets 5–10

Hands-on practice in a Microsoft 365 Business Premium lab tenant with a
test user and an Intune-enrolled Windows 11 VM. All ten tickets done;
this file covers Tickets 5–10. Screenshots are real and redacted —
no tenant domain, user addresses, IDs, or secrets appear in them.

## Ticket 5 — Intune configuration profile: 5-minute screen lock — DONE Nov 22

- Profile: "Practice - Screen lock 5 minutes", Custom OMA-URI route.
  - OMA-URI: ./Device/Vendor/MSFT/Policy/Config/LocalPoliciesSecurityOptions/InteractiveLogon_MachineInactivityLimit
  - Data type: Integer, Value: 300. Assigned to All users.
- Why Custom OMA-URI: the friendly "Interactive Logon: Machine inactivity
  limit" entry is no longer in the Settings Catalog picker, and the
  Administrative Templates route did not surface it either — the setting
  still exists in Windows, so the raw OMA-URI address was used instead.
- First create attempt did not save: the wizard was stopped after the
  settings step, before Assignments and the final Create — nothing was
  saved until the wizard was run end to end.
- Proof: PowerShell on the Win11 VM (DESKTOP-TJ3HUP4) read
  InactivityTimeoutSecs = 300, and the VM locked on its own after
  5 idle minutes.
- Lesson: a configuration profile *sets* a thing; a compliance policy
  *judges* a thing (Secure Boot, TPM). Do not confuse the two.
- Screenshots:

  ![PowerShell showing InactivityTimeoutSecs = 300](screenshots/image-c37f0e75.png)

  ![Profile assignment: All Users, Active](screenshots/image-a7b38c9f.png)

## Ticket 6 — Teams team + No-GIFs messaging policy — DONE Nov 22

- Team: "IT Support Practice", Private, built from the existing Ticket 2
  Microsoft 365 group — no second group created. Admin as owner, test
  user added as member.
- Policy: "Practice - No GIFs" — Giphy in conversations Off, everything
  else matching Global (memes On, stickers On). Assigned to the test user
  only; admin keeps Global, so the admin still sees GIFs.
- Proof: as the test user, the emoji/sticker picker shows All / Emoji /
  Stickers — no GIF tab. Chat and file attach still work. (GIFs took a
  sign-out/sign-in to disappear — Teams policy propagation lags.)
- Lesson: a policy nobody is assigned to does nothing; the assignment is
  the step that makes it real. In real IT work this is how chat is kept
  professional and outside content is blocked.
- Screenshots:

  ![IT Support Practice team and members](screenshots/image-6b649f7b.png)

  ![Emoji/sticker picker with no GIF tab](screenshots/image-0ecb9256.png)
- OPEN ITEM — do not delete anything yet: a second "IT Support Practice"
  team shows in the Teams list. Its full name, email and members were
  never checked. Identify it before touching it.

## Ticket 7 — Second Conditional Access policy — DONE Nov 22

- Policy: "Test - Require compliant device", Report-only (never On).
  Test user only, admin excluded. Grant = only "Require device to be
  marked as compliant" (not MFA — MFA is the first policy's job).
  No Conditions.
- What went wrong, and the fix: the policy was created with Target
  resources unset — Included resources read "No resources" — so it
  matched no sign-in and every result read "Report-only: Not applicable".
  Fixed Nov 22: Target resources set to "All resources (formerly
  'All cloud apps')" and saved.
- Proof: fresh test-user sign-in to Outlook on the web FROM the Win11 VM
  after the fix, opened in the Entra sign-in logs — the Report only tab
  reads Success for BOTH policies: "Test - Require MFA for Testuser"
  (Mfa) and "Test - Require compliant device" (RequireCompliantDevice).
  The VM DESKTOP-TJ3HUP4 is Microsoft Entra joined, MDM Intune,
  Compliant Yes. A sign-in from the host browser (not the VM) cannot
  prove this policy — Entra has no device to judge.
- Screenshots:

  ![Report-only tab: both policies Success](screenshots/image-da08637f.png)

  ![Device list: DESKTOP-TJ3HUP4 Compliant Yes](screenshots/image-700d1792.png)
- Lesson: when a CA policy reads "Not applicable", check Target resources
  first — a policy that targets nothing can never match.

## Ticket 8 — OneDrive external sharing — DONE Nov 23

- Starting value noted first: OneDrive external sharing was the most
  permissive setting (Anyone). SharePoint's value was left alone.
- Change made Nov 22: OneDrive set to Existing guests (middle option).
- Test file: "Practice sharing test - delete me", created in OneDrive on
  the web as the test user, shared to Specific people, admin only,
  Can view.
- Still needed to call it done: (1) DONE Nov 22 — as admin
  (the admin), opened the sharing email
  from the test user and opened the file in Word — it opened; (2) DONE
  Nov 23 — the sharing link pasted in a signed-out private window
  demanded a sign-in, so it is not an Anyone-link. Ticket 8 DONE.
- Side fix found during verification, NOT part of the ticket: DC01 could
  not resolve internet names — `nslookup outlook.com` timed out.
  Forwarders were added first (`Get-DnsServerForwarder`, then
  `Add-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1`) and saved fine,
  but DC01 still could not reach 8.8.8.8. Root cause found Nov 22:
  VMnet8's subnet had drifted to 192.168.244.x (host adapter
  192.168.244.1) while DC01 kept its static 192.168.243.10 with gateway
  192.168.243.2 — the VMs and the NAT network were on different
  subnets, so the gateway never answered. Fix: Virtual Network Editor,
  select VMnet8, set Subnet IP back to 192.168.243.0 (the network
  address, not the .2 gateway — VMware restores .2 itself). Proof:
  `ping 192.168.243.2` answered in under 1 ms and `nslookup
  outlook.com` resolved. Lesson: static IPs do not follow a subnet
  change — if a DC ever cannot reach its gateway again, check the
  VMnet8 subnet first. Likely cause: a VMware update/repair or a
  Restore Defaults regenerated the subnet; the host lease was already
  .244 from that morning, so nothing done in the lab caused it.
  Tailscale was ruled out (disconnected, ping still failed).
  Note: dnsmgmt.msc is not installed on DC01.

## Ticket 9 — Defender for Business review — DONE Nov 24

Read-only ticket — nothing changed, only read and written down.

- Incidents: 0. Cases page showed "No incident cases found", 0 items,
  attack disruptions None in the last 30 days.
- Alerts: 0. Alerts page showed "0 Alerts" (filter: New, In progress).
- Devices: Defender's Assets > Devices list was empty — Total 0.
  DESKTOP-TJ3HUP4 is not onboarded to Defender for Endpoint, so there
  is no risk level or exposure level to read in Defender. Intune
  enrollment and Defender onboarding are separate steps.
- Intune side of the same check: Intune admin center > Devices showed
  DESKTOP-TJ3HUP4, Managed by Intune, Compliant (green check), OS
  10.0.26300.9711, primary user Testuser, last check-in 11/22/2026
  11:16 AM. Present and Compliant in Intune, absent in Defender.
- Secure Score: 48.31% (129/267 points), last calculated 11/24.
  Identity 86.89%, Data 55.56%, Apps 36.04%. Top 3 recommended actions
  are all Defender for Office impersonation protection, +3% each:
  (1) ensure intelligence for impersonation protection is enabled,
  (2) move messages detected as impersonated users by mailbox intel,
  (3) enable impersonated domain protection.
- Portal notes: first visit hit the first-time "Hang on! We're
  preparing new spaces" provisioning screen (Nov 23); the next day the
  portal showed the first-run setup wizard ("Let's give people access")
  — skipped, the tenant is already set up. Several home-page cards
  failed to load data (RBAC status, Devices at risk, Risky users) —
  portal slowness, not security findings. An MMA banner warns the
  Microsoft Monitoring Agent stops working Feb 26, 2027 — nothing to
  upgrade with zero devices onboarded.
- Triage order (said back by LaRon in his own words): (1) read the
  alert — device, user, what was detected, how severe; (2) isolate the
  device first if severe, before cleaning, or it keeps spreading;
  (3) check scope — one device or several, one user or a pattern;
  (4) follow the recommended action, verify clean before bringing it
  back; (5) write it down — what happened, what was done, when.

## Ticket 10 — License swap: take the license away, see what breaks, put it back — DONE Nov 24

The only ticket in the pack that breaks something on purpose. Done in
one sitting, license restored the same night — with a detour.

- Before: Outlook on the web, Teams, and OneDrive all opened for the
  test user.
- License removed (admin center > Users > Active users > TestUser >
  Licenses and apps, Business Premium unticked, Save). Waited a few
  minutes, tested as the test user:
  - Teams (desktop app on the VM): blocked — "You don't have the
    required permissions to access this org. Talk to your IT admin
    for more info or switch to another account." Sign-in itself
    worked — the dialog showed the test user's name and address.
  - Outlook on the web: blocked — "Something went wrong", Error 500,
    `OwaUserHasNoMailboxAndNoLicenseAssignedException`. No license,
    no mailbox.
  - OneDrive on the web: STILL OPENED the test file in Word for the
    web. The file list loaded and the document opened. The one result
    that differed from the expected all-fail — license removal had
    not cut OneDrive off yet, and the data is not wiped on the spot.
  - Local OneDrive folder in File Explorer still showed the files —
    cached copies on disk, not proof the service works.
- Admin-side check: the test user showed no license assigned.
- Restore hit a wall: re-ticking Business Premium and saving failed
  with "run out of licenses" — the tenant has exactly 1 paid license
  (the Nov 22 burst) and it was assigned to the admin, LaRon Telford
  (confirmed in Billing > Your products: 1/1 assigned). The test user
  had been running on a leftover trial license — the trial's 25
  licenses died with the trial on Nov 23, and the assignment only
  lingered on the account until it was removed.
- Fix: the single license was MOVED from the admin to the test user
  (untick on LaRon Telford, tick on TestUser, Save). After a few
  minutes all three apps worked again for the test user — Teams
  loaded the BOSS Tech IT team, Outlook inbox loaded with all mail,
  OneDrive loaded the file list. Standing state: the license now sits
  on the test user; the admin is unlicensed (admin portals still work
  without a license; the admin's own mailbox/Teams/OneDrive do not).
  One license covers one user — the lab studies fine this way, with
  the test user licensed and the admin admin-only.
- Device check: Intune admin center > Devices > All devices showed
  DESKTOP-TJ3HUP4 still there, Compliant, fresh check-in 11/24/2026
  08:48 PM.
- Answers (said back by LaRon): (1) removing a license stops
  everything needing a license — the services it pays for — but does
  not delete the account, change the password, or wipe the data;
  sign-in still works. (2) Check the license first when a user says
  email stopped working, because an account can exist and sign in
  fine with no license at all, and a license is a checkbox, not a
  rebuild. (3) This ticket went last because every other ticket in
  the pack needs the license to work.
