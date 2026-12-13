# Phase 0: Tenant Setup and Break-Glass Accounts

## Goal
Set up a Microsoft Entra ID lab tenant and create emergency-access
(break-glass) accounts before building any policies.

## Environment
- Tenant: default Entra ID Free tenant from a new Azure free account
- Why this tenant: the Microsoft 365 Developer Program sandbox requires a
  qualifying subscription (e.g. Visual Studio Pro/Enterprise), which I don't
  have, so I used the free Entra tenant instead
- P1/P2 features: to be tested later with a trial license

## What I did
1. Created an Azure free account (card used for identity verification only)
2. Signed in to the Entra admin center and confirmed the tenant and its
   primary domain
3. Created two cloud-only break-glass accounts (`bg-admin1`, `bg-admin2`)
   on the `.onmicrosoft.com` domain
4. Assigned both the Global Administrator role
5. Generated long random passwords and stored them offline
   (not in this repo)
6. [Created a daily admin account `lab-admin`, if you did]

## Why break-glass accounts
If a Conditional Access policy or an MFA problem locks out every normal
admin, these accounts are the way back in. They are:
- Cloud-only (no dependence on on-prem sync or a custom domain)
- Permanently assigned Global Administrator
- Not used day to day
- To be excluded from Conditional Access policies later, with sign-in
  alerts added in the monitoring phase

## Issues I ran into
- The "Create a tenant" form required an Azure subscription and resource
  group, and the subscription didn't appear in the dropdown. A custom
  subscription filter in the portal was hiding it. [Update with what
  actually fixed it, or note that I used the default tenant instead.]

## Next