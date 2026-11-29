# Microsoft 365 Business Practice — Shared Mailbox, Group, Mail Flow & Password Reset (Home Lab)

**Date:** November 15, 2026
**Environment:** Microsoft 365 Business Premium trial tenant, Windows 11 VM managed by Intune. Practice lab only — not a production procedure. Trial ends November 23, 2026.

## What I did

Worked the first four tickets of a 10-ticket Microsoft 365 Business practice pack, in order: a shared mailbox, a Microsoft 365 group, a mail flow rule, and self-service password reset.

### Ticket 1 — Shared mailbox

Created a shared mailbox called **IT Support** in the Exchange admin center and gave the test user **Full Access** and **Send As** on it — two separate permissions on the same Delegation page, not to be mixed up.

Proved it in Outlook on the web as the test user: the IT Support mailbox appears in the folder list with its own Inbox, Drafts, and Sent Items, and a new mail from it shows the shared mailbox in the From line, not the test user's own account.

A shared mailbox has no password of its own. Access is delegated, never shared by handing out a password — that is the whole point of it over a distribution group, which just sends a copy to everyone's own mailbox with no shared inbox to work from.

### Ticket 2 — Microsoft 365 group

Created a Microsoft 365 group called **IT Support Practice**, set to **Private**, with the test user as a member (2 members total). Role assignment was left at No — that setting is only for groups that need to carry admin roles, and it locks the group down.

It shows in Outlook under Groups with its own inbox (welcome email), plus Files and Events tabs — the shared calendar and SharePoint site that come with a Microsoft 365 group. A Microsoft 365 group is a mailbox *plus* a calendar *plus* files; the shared mailbox in Ticket 1 is only a mailbox.

### Ticket 3 — Mail flow rule

Created a mail flow rule (transport rule) in Exchange: it applies to mail sent **outside the organization** and appends a disclaimer. Mode: **Enforce**.

The rule did not fire at first, and the troubleshooting is the lesson. The first test emails were sent before the rule was finished, then the rule was found switched off — its Last execution column was blank because it had never run once. After switching it on, the next test still came back clean: rule changes take a few minutes to spread through Exchange. A message trace on the test email showed Receive, Submit, TRANSFER, Send external — and no transport rule event, so the rule never touched that message. One more fresh test after the wait came back with the disclaimer on it. The rule works; it just needed to be on, in Enforce, and given time to propagate.

The disclaimer used on the test: "This email was sent from BOSS Tech IT, a practice lab environment. If you received this in error, please disregard it."

Mail flow rules are server-side — they stamp mail no matter which app sends it and whether the user remembered. That is also why they are dangerous: a wrong condition stamps every email in the company. Test with an external and an internal message, and read both, before calling it done.

### Ticket 4 — Self-service password reset

In the Entra admin center, set self-service password reset to **Selected** and scoped it to the **IT Support Practice** group from Ticket 2 — the group the test user is in. Not All: scoping to one group is the safe rollout pattern.

Tested it for real from the sign-in page. The first attempt hit the same propagation delay as the mail rule — the policy had only just been saved. After waiting a few minutes, the reset went through and the test user signed back in with the new password. The new password was written down straight away: Tickets 5–10 all need it.

SSPR is two parts, not one — the policy that allows it, and the authentication method the user already registered. When a user says "password reset doesn't work", check registration first.

## Key learning

Two of these four tickets looked broken and were not: the mail flow rule was switched off, and both the rule and the password-reset policy needed a few minutes to reach the service before they would fire. When a new setting does nothing, check whether it is actually on and in Enforce, then check the timing — a message trace that shows no rule event at all means the rule never looked at the message, which points at the rule, not at delivery. All nine test emails in the trace showed Delivered, so the missing copies in Gmail were Gmail-side (threaded together / Spam), not a delivery failure.

## Screenshots

![IT Support shared mailbox in the Outlook folder list](screenshots/shared-mailbox-folder-list.png)

![New mail sending from the shared mailbox (address redacted)](screenshots/shared-mailbox-send-as-redacted.png)

![IT Support Practice group, Private, 2 members, inbox + Files + Events](screenshots/m365-group-it-support-practice.png)

![External test email arrived with the disclaimer appended](screenshots/mail-flow-disclaimer-proof.png)

## Still to do

Tickets 5–10 are done and posted — see [M365 Business Practice Pack — Tickets 5–10](https://github.com/RonTelford/Entra-Intune-Lab/blob/main/m365-business-pack-tickets-5-10.md). The final 10-question test is still to do.
