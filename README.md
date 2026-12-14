# Microsoft Entra ID Home Lab

A hands-on lab in a free Microsoft Entra ID tenant. I'm learning identity
and access management and helpdesk support for a cybersecurity / IT path
(Security+).

Tags: [Free] = Entra ID Free, [P1]/[P2] = needs a trial license.

## Phase 0: Setup
- [x] Create Azure free account and lab tenant
- [x] Create two break-glass (emergency access) accounts
- [x] Set up Git repo and make first commit
- [x] Review Security Defaults

## Phase 1: Users, groups and roles
- [x] Create test users by hand
- [ ] Bulk create more users from a CSV
- [x] Create security groups
- [x] Invite a guest user (B2B)
- [x] Assign a least-privilege role and test its limits

## Phase 2: Authentication
- [x] Enable Microsoft Authenticator and Temporary Access Pass in the policy
- [x] Issue a Temporary Access Pass and sign in with it
- [ ] Register an authenticator method for a test user
- [ ] Optional: register a passkey / hardware key

## Phase 3: Helpdesk scenarios (working as Helpdesk Administrator)
Each scenario is written up as a ticket in `helpdesk/tickets.md`.
- [ ] Forgotten password: reset and require change at next sign-in
- [ ] Lost phone: issue a TAP and re-register MFA
- [ ] "I can't sign in": diagnose with sign-in log error codes
- [ ] New hire onboarding: create user, set properties, add to group
- [ ] Offboarding: disable account, revoke sessions, remove groups
- [ ] Access request: add a user to a group
- [ ] Guest access: fix or resend a pending invite
- [ ] Escalation: a request outside Helpdesk permissions, documented and escalated

## Later (paused for now)
- [ ] Applications: app registration, secrets, Graph permissions, SSO
- [ ] Conditional Access [P1]
- [ ] Identity protection and PIM [P2]
- [ ] Logs and KQL
- [ ] Self-service password reset [P1]

## Wrap-up
- [ ] Summary of what I learned
- [ ] Clean up test users and the trial