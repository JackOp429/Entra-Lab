# Phase 2: Authentication and MFA

## Goal
Enable stronger sign-in methods and understand how a Temporary Access
Pass (TAP) lets a new user sign in and register MFA without a password incase lockouts happen.

## What I did
1. Reviewed the Authentication methods policy and enabled Microsoft
   Authenticator so that everyone is told to enroll in MFA.
2. Enabled Temporary Access Pass with these settings:
   - Minimum lifetime: 1 hour
   - Maximum lifetime: 1 day
   - Default lifetime: 1 hour
   - Length: 12 characters
   - Require one-time use: Yes
3. Issued a TAP for Avery Brooks (Users > Avery Brooks > Authentication
   methods > Add authentication method)
4. Signed in as Avery in a private browser window using the TAP
5. Registered Microsoft Authenticator after signing in
6. Adding a new Password afterwards to have multiple ways to sign in setup.

## Why a Temporary Access Pass
A TAP is a short-lived passcode an admin issues so a user can sign in and
register MFA or passwordless methods without a password. Because it
expires and works only once, it is safer than sending a temporary password
and it helps with onboarding and recovery for locked-out users.

## Evidence
The sign-in log for Avery shows Temporary Access Pass as the authentication
method, with Succeeded = true (Authentication Details tab).

Other entries in the log:
- Error 50055: password expired. Expected, because I set "require password
  change at first sign-in" when creating the user.
- Error 50140: "Stay signed in?" prompt interrupting the sign-in. Harmless.

Note: the portal shows times in UTC.

## Screenshots
Temporary Access Pass policy settings

![Temporary Access Pass settings](../screenshots\TAP-settings.png)

Avery's sign-in log

![TAP sign-in in the log](../screenshots\Sign-in-logs.png)

Avery's sign in success

![TAP sign-in success](../screenshots\TAP-success.png)

## Things I learned
- Narrowing Authenticator to specific groups can lock out admin accounts
  that are left out, so I targeted all users.
- Authentication Details can appear on a different row than the final
  Success entry for the same sign-in. Here the TAP was recorded on the
  row marked "Interrupted" (error 50140, the "Stay signed in?" prompt),
  and the authentication itself succeeded.

## Still to do
- Self-service password reset (needs a P1 trial for full features)
- Optional: register a passkey (Ideally a hard key such as a Yubikey, I will update once I have one to test.)