# Helpdesk Tickets

Simulated support tickets, handled as Avery Brooks (Helpdesk Administrator)
in a lab tenant. All users and data are fake.

## Ticket template

| Field | Details |
|---|---|
| Ticket | Short title |
| Reported by | Fake user |
| Report | What the user said, in their words |
| Checked | Logs and settings I looked at |
| Action | What I did, and the role I used |
| Resolution | The outcome, and how I verified it |
| Notes | What I'd do differently, or when to escalate |

Rules for every ticket:
- Verify who is asking before changing anything (in real life: manager
  confirmation, call back to a known number).
- Use the least privilege needed.
- Never write passwords, TAP codes or real personal data in a ticket.

---

## Ticket 01: Forgotten password
| Field | Details |
|---|---|
| Ticket | User forgot their password |
| Reported by | Morgan Diaz (HR) |
| Report | "I can't remember my password and I'm locked out." |
| Checked | Morgan's sign-in log; Morgan's assigned roles |
| Action | First reset attempt as Avery (Helpdesk Admin) was denied. Found Morgan held Security Reader, which is outside Helpdesk's reset scope. Changed her role to Reports Reader and retried. |
| Resolution | Reset succeeded; Morgan was forced to choose a new password at sign-in. |
| Notes | Helpdesk can only reset passwords for non-admins and certain low-level roles. Anything higher gets escalated. Going forward, there should be a way to setup resets to people with the authority to do so, this can be done in several ways. |

**Evidence**

Logged into Avery's account:

![Avery's Entra](../screenshots/Avery-login.png)

Reset denied before the role change:

![Reset denied](../screenshots/failed-reset.png)

Reset succeeded after the role change (temporary password hidden):

![Reset succeeded](../screenshots/success-reset.png)

Takeaways:
Escalation is always going to be a factor, even simple options such as resetting passwords aren't available to everyone.
There are ways to prevent this from happening such as setting up protocols to enable 2FA password resets via ENABLED METHODS such as an MFA authenticator app, which would be close to ideal if hardware keys didn't exist.