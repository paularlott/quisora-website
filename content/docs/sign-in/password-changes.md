---
title: "Password expiry and new passwords"
linkTitle: "Password expiry"
description: "Make passwords expire after a number of days, or ask one person to choose a new password."
weight: 15
---

There are two ways to make someone choose a new password the next time they sign in with it:

- **Password expiry**, for a whole organization: passwords expire a set number of days after they were set.
- **Ask for a new password**, for one person: for example, when their password may have been seen by someone else.

Both only stop a sign-in **with the password**. Someone who signs in with a passkey alone, or through a sign-in
provider, never typed the password, so they go straight through. The next time they use the password, they are asked.

## Password expiry

Password expiry is off by default, and there is no server-wide setting.

{{< tip >}}
Current NIST guidance advises against making people change passwords on a schedule. People then pick predictable
changes, such as `Summer2026!` followed by `Autumn2026!`, which makes passwords weaker. Turn it on only if your own
policy requires it.
{{< /tip >}}

To turn it on for an organization:

1. As a super admin, open **Organizations** and edit the organization.
2. Open the **Passwords** tab.
3. In **Passwords expire after (days)**, enter a number from 1 to 3650. Leave it empty for passwords that never expire.
4. Optionally turn on **Not when a second factor is used**. Then a sign-in that also uses an authenticator app, a
   passkey or an emailed code is not held up by an expired password.
5. Choose **Save changes**.

{{< screenshot name="sign-password-expiry" alt="The Passwords tab of the Edit organization dialog: passwords expire after 90 days, not when a second factor is used, and the lockout settings" class="max-w-2xl" >}}

A password's age counts from when it was last set, or from when you turned expiry on, whichever is later. So turning
it on doesn't expire every old password that day: everyone gets the full number of days. Changing the number while it
stays on keeps that start date. Turning it off and on again starts it afresh.

Where to see it:

- The organization's **Overview** shows the setting under **Password expiry**.
- A user's page in the console shows when their password expires.
- Each person's account page shows when their password expires, with a warning in the last 14 days. They can change
  it there before it does.

## Asking one person for a new password

1. In the console, open **Users** and choose the person.
2. Choose **Ask for a new password**, and confirm.

The button shows only for someone who has a password, and never on your own page. **Stop asking for a new password**
takes it back.

Asking does not sign the person out. If someone else may know the password, also choose **Sign out everywhere**, or
**Remove password** to stop the password working at once.

The request ends as soon as the person sets a password in any way: on their account page, at sign-in, through a reset
link or through an invitation. Removing their password ends it too.

## What the person sees

After their password, and after their second factor if they have one, the sign-in asks for a new password before it
goes on. It says why: the password has expired, or an administrator asked for a new one. The second factor comes
first, so someone who has only stolen the password can't choose the new one.

{{< screenshot name="sign-new-password" alt="The sign-in page asking for a new password: Your password has expired. Choose a new one to finish signing in, with New password and Confirm new password" class="max-w-sm" >}}

The new password follows the organization's rules, such as its shortest length, and can't be the one just used.
Saving it signs the person out of every other session, then signs them in. They have 10 minutes. After that, they
start the sign-in again.

## In the audit log

| Event | When |
| --- | --- |
| `login.password_change_due` | A sign-in was held for a new password. The `reason` is `expired` or `required`. |
| `user.password` | The person set their new password. |
| `user.update` | Someone asked for a new password, or stopped asking (`changed.password_must_change`). |
| `org.update` | The organization's expiry changed (`changed.settings.password_max_age_days`). |

See [Audit log](/docs/running/audit-log/) for where the events go.
