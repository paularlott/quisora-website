---
title: "Signing in to Quisora"
linkTitle: "Signing in"
description: "Passwords, passkeys, second factors, upstream providers, sessions and protecting administrators."
weight: 120
---

This section is about how people sign in to Quisora, and the rules that protect their accounts. How your apps send
people here is in [Connecting applications](/docs/applications/).

## What you can do here

- Choose how people sign in: [ways to sign in](#ways-to-sign-in)
- Invite people: [inviting people](#inviting-people)
- Set how long people stay signed in: [sessions](#sessions)
- Add passkeys and authenticator apps, and require a second factor: [second factors](/docs/sign-in/second-factors/)
- Make passwords expire, or ask one person for a new password: [password expiry](/docs/sign-in/password-changes/)
- Let people sign in with Google, Microsoft or your own single sign-on: [upstream providers](/docs/sign-in/providers/)
- Let people from another organization in as guests: [guest accounts](/docs/sign-in/guest-accounts/)
- Keep administrator accounts safe: [protecting administrators](/docs/sign-in/protecting-administrators/)

Who may use a tenant's apps (everyone, or only the people you choose) is set in [Access](/docs/access/).

## Where people sign in

Each organization has its own sign-in page at `/o/<org>/login`, where `<org>` is the organization's name or its id.
Your applications send people there, so most people never type it. The account page is `/o/<org>/account`.

{{< screenshot name="login" alt="An organization's sign-in page with two Continue with buttons, a passkey button and an email field" class="max-w-3xl" >}}

Visiting `https://id.example.com/` itself signs no one in: it tells a signed-out visitor to start from their
application or their organization's sign-in link, unless the server lets people
[find their organization by name](#finding-an-organization-by-name). Administrators of the primary organization sign in
at `/admin`.

Where an organization has [sender codes](/docs/access/verifying-senders/) on, its sign-in page also links to **Verify a
sender**, where people check that a message really came from its sender.

A browser keeps one session per organization. Being signed in to one organization is not being signed in to another.

### Finding an organization by name

Some applications cannot send people to their own organization's sign-in page: one address serves every
organization, such as an AI assistant's connector or a shared portal, so the person has to say which organization they
belong to. Listing the organizations would show every visitor who uses your server. Instead, the home page can ask for
the organization's **name** (the `acme` of `/o/acme/login`) and take the person to that organization's sign-in page.
They still sign in there, under the organization's own rules.

{{< screenshot name="find-org" alt="The home page: Acme Corporation offered as used in this browser, and a box for an organization's name" class="max-w-3xl" >}}

Turn it on for the server with `server.find_org_by_name = true` (`--find-org-by-name`,
`QUISORA_FIND_ORG_BY_NAME=true`). It is off by default, and while it is off nobody is offered the option. Then each
organization chooses whether it can be found: its administrators switch **Find this organization by its name** on its
**Overview** (or `PUT /api/orgs/{org}/find-by-name`), and super admins can also switch it on the **General** tab of
the organization's **Edit** dialog. Until then the home page answers its name as one that does not exist.

{{< screenshot name="find-org-switch" alt="The Home page card on an organization's overview, with the Find this organization by its name switch on" class="max-w-2xl" >}}

- **People type the name** in any letter case. If the name matches the first part of your application's address, they
  can paste that address instead: `https://acme.example.com/home` finds `acme`. It does not have to match; it only
  makes it easier.
- **Nothing is listed.** A name that finds no organization gets the same answer whatever the reason. One address may
  try 20 names a minute, found or not, and the first refusal is recorded in the audit log.
- **The browser remembers** the last five organizations it found and offers them above the box, each with a way to
  forget it. Nothing is chosen for the person, so someone who works in several organizations, such as a help desk,
  just picks another. Renaming an organization, or switching it off, makes browsers forget it.
- **Signed in,** the home page still takes a name, and links to the person's account.

The name is not a secret: it is already in the organization's sign-in link. To stop people finding it, switch it off.

## Ways to sign in

Each organization chooses its methods. A super admin edits the organization on the **Organizations** page and opens
the **Sign-in** tab. Each
tenant can narrow the methods for its applications, never widen them: open the tenant and choose **Edit sign-in
rules**.

{{< screenshot name="sign-tenant-rules" alt="The Edit sign-in rules dialog of a tenant: who can sign in, sign-in methods and providers" class="max-w-2xl" >}}

| Method | What it is |
| --- | --- |
| **Password** | Users choose their own passwords through an invitation. Administrators never set them. **Allow password reset** sends a reset link by email. |
| **Passkey** | A fingerprint, face or device PIN, as the whole sign-in or as the second factor after a password. See [Second factors](/docs/sign-in/second-factors/#passkeys). |
| **Providers** | "Continue with" Google, Microsoft or your own single sign-on. See [Upstream providers](/docs/sign-in/providers/). |

## Inviting people

New users get an **invitation link**. The administrator sees it, or Quisora emails it when the server sends email. It
works once and lasts 7 days. With it the user sets a password, creates a passkey, or both.

A user has one invitation at a time: a new one replaces the last. The link keeps working until set-up is finished, so
if something fails half way (a password the policy refuses, say), the user simply tries again.

{{< tip "warning" >}}
Accepting an invitation replaces every way the user signed in before, all at once: passkeys, connected providers, API
tokens and sessions stop working. That is also how someone who lost everything gets back in.
{{< /tip >}}

When someone changes a way into their account (a password, authenticator app, passkey, recovery codes or a connected
provider), anything half done for that account stops working and they start again. That includes a sign-in waiting for
its second factor, and unused invitation and reset links.

## Sessions

Browser sessions last 7 days from sign-in and end after 24 hours without use. An organization can set shorter
lengths on the **Sessions** tab of its dialog, never longer. For managers and above, a session lasts at most 12 hours, and ends after 1 hour
without use. The primary organization's settings cover the super admins, so only super admins change them.

Users see their sessions on their account page and can end any of them. Administrators can end a user's sessions from
the user's page. Changing a password signs the user out everywhere else.

A user holds at most 100 sessions at once (`limits.sessions_per_user`). A sign-in is never refused for it: the sessions
used least recently end instead, as if signed out, and each is recorded as `login.session.evict`. The session just
made is always kept.

Signing out and ending a session are not the same:

| | Signing out of this browser | Ending a session from elsewhere, signing out everywhere, a lock-out |
| --- | --- | --- |
| The browser session | ends | ends |
| Applications' sign-ins without `offline_access` | end | end |
| Applications' sign-ins with `offline_access` | go on until they expire | end |
| [SSH certificates](/docs/ssh/revoking-and-rotating/) issued in the session | go on until they expire | are revoked |

To end everyone's sessions at once, or lock one person out, see
[Emergency sign-out and lock-out](/docs/security/emergency-sign-out/).
