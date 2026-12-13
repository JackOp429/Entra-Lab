# Phase 1: Users, Groups and Roles

## Goal
Create test identities, organize them into groups, and confirm that
least-privilege roles limit what an admin can do. Essentially making sure that the roles don't give users extra permissions.

## What I did
1. Created two test users by hand (Avery Brooks, IT; Morgan Diaz, HR) with
   job title, department, office and usage location filled in
2. Created two security groups, `SG-IT` and `SG-HR`, with assigned
   membership, and added each user to the matching group
3. Invited an external guest user (B2B). The invite is still pending, so
   the guest hasn't accepted it
4. Assigned the Helpdesk Administrator role to Avery Brooks and a role to the other user that was added.

## Why groups
Access to tools is assigned to groups instead of
individuals, so changing someone's group changes their access in one step. Along with this,
when the number of people in a group increases, 
these permissions can be handled for the group instead of per individual.

## Role test: Avery Brooks (Helpdesk Administrator)

| Role | Action tried | Result |
|---|---|---|
| Helpdesk Administrator | Reset password for a regular user | Allowed: works for non-admins and other Helpdesk Administrators |
| Helpdesk Administrator | Reset password for an admin account | Denied: doesn't work for higher admin roles |

Takeaway: Helpdesk Administrator can handle password resets for regular
users but can't open or change security settings. This is showing least privilege 

## Screenshots
![Avery's assigned roles](../screenshots/phase-1-avery-assigned-roles.png)
![Account recovery denied](../screenshots/phase-1-account-recovery-denied.png)

## Still to do
- Bulk create more users from a CSV
- Create a script to add users from a CSV, along with adding roles and permissions without much intervention.