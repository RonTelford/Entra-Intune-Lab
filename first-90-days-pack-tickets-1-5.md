# First 90 Days Pack — Tickets 1–5

What an IT support tech should know in the first 90 days on the job.
Worked in order, December 7, 2026, in the lab tenant (cloud-only Entra
ID + Intune; the real job runs hybrid AD, so the lab answers are the
cloud-only version — the hybrid difference is called out where it matters).

## Ticket 1 — New user, first day (Entra ID)

**Scenario:** A new hire starts Monday. They need an account before
anything else works — no account, no email, no Teams, no device sign-in.

**What I did:**

- Created the practice hire Chris Jordan in the Microsoft 365 admin
  center: first name Chris, last name Jordan, username cjordan, strong
  temporary password, "Require this user to change their password when
  they first sign in" checked.
- Checked the license first, like the ticket says. The wizard showed
  Licenses (0): "You're out of licenses. If you turn this on, we'll try
  to buy an additional license for you." The one paid Business Premium
  license in this tenant sits on the test user, so Chris was created
  **without a product license** — no mailbox, no Teams, no OneDrive
  until a license frees up. Did not buy one.
- Added Chris to the "IT Support Practice" Microsoft 365 group. The
  group now has 3 members: Chris Jordan, LaRon Telford, TestUser.

**Proof screenshots:**

- `ticket1-add-user-basics.png` — new-user basics filled in
- `ticket1-no-licenses.png` — 0 licenses free, created without one
- `ticket1-group-members.png` — IT Support Practice members, Chris listed

**What this teaches:** The account comes first, but the license is what
turns the account into a working mailbox. Check the counts before you
promise a new hire anything — one license in this tenant, and it's
already taken.

## Ticket 2 — "I forgot my password" (Entra ID, SSPR)

**Scenario:** A user forgot their password and can't sign in. Fix it
without just handing them a new one over the phone every time.

**What I did:**

- Checked the two things SSPR needs. First, the setting: Entra admin
  center > Protection > Password reset is set to **Selected** and scoped
  to the IT Support Practice group. Chris is in that group, so the
  setting covers him.
- Second, the registration: Chris's Authentication methods page showed
  nothing registered — no Authenticator, no phone, no email. The
  setting was right and SSPR would still have failed him, because
  registration is the second half.
- Fixed it by registration, not by touching the setting: signed in as
  Chris in a private window, changed the password at first sign-in
  (the forced change from Ticket 1), and enrolled Microsoft
  Authenticator on an iPhone 16 Pro Max. The Security info page now
  shows Authenticator registered and the password last updated at
  first sign-in.
- The admin password-reset step was skipped on purpose: Chris already
  changed his password signing in, so resetting it again would have
  been busywork.

**Proof screenshots:**

- `ticket2-sspr-selected-scoped.png` — SSPR Selected, scoped to IT
  Support Practice
- `ticket2-chris-no-methods.png` — Chris's Authentication methods,
  nothing registered (the before)
- `ticket2-chris-authenticator-registered.png` — Authenticator enrolled
  on the iPhone, password changed at first sign-in (the after)

**What this teaches:** Self-service password reset is two parts, not
one — enabled AND registered. If you only check the setting, you'll be
surprised at the proof step.

## Ticket 3 — Is this device healthy? (Intune)

**Scenario:** A user's laptop "isn't working right." Before you touch
anything, check whether the device itself is healthy and talking to
Intune.

**What I did:**

- Intune admin center > Devices > All devices: one device in the
  tenant, DESKTOP-TJ3HUP4, managed by Intune, corporate-owned, Windows
  10.0.26300.9974, **Compliant**.
- Opened the device: last check-in 12/7/2026, 7:52 PM. Management name
  shows the December 4 re-enrollment, primary user TestUser.
- Ran `dsregcmd /status` — on the wrong machine first. The first runs
  were on DC01 (a domain controller), which showed DomainJoined YES and
  AzureAdJoined NO, because a DC is only in AD, not Entra. Switched to
  the Win11 VM console and re-ran it there: **AzureAdJoined YES,
  DomainJoined NO, EnterpriseJoined NO**, DeviceAuthStatus SUCCESS,
  TpmProtected YES. Cloud-only join, and the Ticket 8 recovery (TPM
  re-added, device re-joined) is still holding.
- Forced a fresh check-in: Company Portal > Devices > the device >
  Sync. Last sync 12/7/2026, 8:00:52 PM was successful.

**Proof screenshots:**

- `ticket3-all-devices-compliant.png` — one device, Compliant
- `ticket3-device-detail-last-checkin.png` — last check-in 7:52 PM
- `ticket3-dsregcmd-device-state.png` — Device State, YES / NO / NO
- `ticket3-company-portal-sync-successful.png` — sync successful 8:00:52 PM

**What this teaches:** Compliance is the first device check, not the
last. And the join values tell you which world you're in — cloud-only
or hybrid — before you start troubleshooting the wrong one. Check which
machine you're actually on before trusting the output: a DC will always
answer like a DC.

## Ticket 4 — Deploy an app to a group (Intune)

**Scenario:** The team needs an app on their devices. Don't walk to each
desk — deploy it from Intune and prove it landed.

**What I did:**

- Intune admin center > Apps > All apps > Add: Microsoft Store app
  (new), **Basic Calculator - Free** (JDA Apps, UWP, install behavior
  User).
- Assigned it to the IT Support Practice group as **Required** —
  deadline "as soon as possible," toast notifications on. Required
  pushes; Available would only have listed it and waited.
- Created it, confirmed it in All Apps, then checked the VM: Company
  Portal > Downloads & updates showed only Windows Terminal at first —
  the device hadn't checked in yet. Hit Sync, waited, and Intune >
  Apps > Basic Calculator > Monitor > Device install status showed
  **DESKTOP-TJ3HUP4 Installed**, version 1.1.21.0, 12/7/2026, 8:30 PM.

**Proof screenshots:**

- `ticket4-app-required-assignment.png` — Required to IT Support Practice
- `ticket4-app-review-create.png` — review page, Basic Calculator - Free
- `ticket4-app-created-all-apps.png` — app listed in All Apps
- `ticket4-company-portal-before-install.png` — Company Portal before
  the check-in: only Windows Terminal installed
- `ticket4-monitor-installed.png` — Monitor shows Installed, 8:30 PM

**What this teaches:** Assignment type is the decision — Required
pushes, Available waits. And you don't tell the user it's done until
the install status says so, not when you click Create. If it hasn't
landed, sync first before declaring it broken.

## Ticket 5 — One inbox for the whole team (Exchange)

**Scenario:** A team needs one inbox they all work from — mail comes in,
anyone on the team answers it, nobody answers the same email twice.

**What I did:**

- Exchange admin center > Recipients > Mailboxes > Add a shared
  mailbox. First attempt failed: the name "IT 123" has a space, and an
  alias can't have a space — Exchange rejected it with a validation
  error. Retried as one word and it created: **ITSupport123**, alias
  IT123, 49.5 GB quota, never logged in yet.
- Delegation: opened the mailbox > Delegation > Read and manage (Full
  Access). The picker only lists TestUser — he's the only person in the
  tenant with a mailbox. Chris has no mailbox (no license) and the
  admin has none, so neither shows up. Added TestUser with Full Access.
  Send As is still (0) — not granted yet.
- Still to do (user-side proof): sign in as the test user to Outlook on
  the web, add the shared folder, and send a test mail to watch it land
  in the shared inbox instead of the test user's own inbox.

**Proof screenshots:**

- `ticket5-shared-mailbox-general.png` — ITSupport123, alias IT123,
  49.5 GB, not logged in yet
- `ticket5-shared-mailbox-delegation.png` — Delegation tab, Full Access (1)
- `ticket5-delegation-picker.png` — the picker: TestUser is the only
  mailbox-enabled user
- `ticket5-delegation-testuser-full-access.png` — Full Access granted to
  TestUser

**What this teaches:** A distribution group only sends a copy to
everyone's own mailbox — two people answer the same email twice. A
shared mailbox is one inbox the team works from together, and access
is by delegation, not by password — a shared mailbox has no password of
its own. And an alias is the part before the @ in the address, so it
can't have a space.

---

Lab: Windows Server 2025 AD lab (DC01 192.168.243.10, DC02
192.168.243.11), Win11 VM DESKTOP-TJ3HUP4 (192.168.243.128), VMnet8
NAT, cloud-only Entra ID + Intune. Tenant runs on one paid Microsoft
365 Business Premium license, on the test user.
