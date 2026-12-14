---
title: "Verifying senders"
linkTitle: "Sender codes"
description: "Give people a one-time code with your message, so they can check it really came from you."
weight: 40
---

An email asks a customer to pay an invoice into a new bank account. It looks like it came from your finance team. Did
it? Look-alike addresses and copied signatures are easy to fake.

Sender codes let the person who got the message check. The sender makes a short code for that person's address and
adds it to the message, texts it or reads it out. The person enters it on the **Verify a sender** page and sees who
really sent it, from which organization, when, and what it is for.

Use it for messages that are worth faking: a change of bank details, an invoice, a request to act now.

Why it helps:

- **Only the real sender can make the code.** A faked message can't carry a code that verifies.
- **A code works once,** for one sender and one recipient address, for a few days. A code copied from someone else's
  message vouches for nothing.
- **The message never links to the check.** People check it on the sign-in page they already use, so a fake message
  can't send them to a fake page.

## Setting it up

A **super admin** turns it on, one organization at a time.

1. Open **Organizations** and edit the organization.
2. Open the **Sender codes** tab.
3. In **Who may make them**, choose the members of chosen groups, or everyone in the organization. The default is
   nobody.
4. Optionally set **Codes work for (days)**, from 1 to 30. Left empty, the server's setting applies (3 days unless
   changed).
5. Optionally turn on **Suggest addresses**. As people type an address on **Sender codes**, it then suggests people in
   the organization. This shows people their colleagues' addresses, which is why it is off by default. Either way,
   people are offered the addresses they made codes for before.
6. Choose **Save changes**.

{{< screenshot name="sender-settings" alt="The Sender codes tab of the Edit organization dialog: who may make them, how long codes work, and Suggest addresses" class="max-w-2xl" >}}

Codes already made keep working until they run out, whatever you change later.

## Making a code

People who may make codes see **Sender codes** in the left menu of their account.

1. Open **Sender codes**.
2. Under **Make a code**, enter the address you are sending the message to.
3. Optionally fill in **What it is for**, such as *Invoice 4471* or *Change of bank details*. The person sees it when
   they check.
4. Choose **Make a code**. You may be asked to confirm it is you.
5. Copy the code with **Copy code**, and add it to your message. You can also text it or read it out.

{{< screenshot name="sender-codes" alt="The Sender codes page: Check a code, a new code made for billing@globex.example, and Your codes with one live code and one checked" >}}

The code is six letters and digits, such as `K7M-4QX`. It is shown only once. It has no I, L, O or U, so it is easy to
read out.

Don't put a link to the check page in your message. Tell people to check the code under **Verify a sender** on the
sign-in page they already use.

**Your codes** lists your codes until they run out: who each is for, when it was made, when it runs out, and whether
it is live, checked or withdrawn. **Withdraw** stops a live code working.

## Checking a code

There are two places to check a code. Both check codes from every organization on the server.

- **Without an account:** the **Verify a sender** page, at `https://id.example.com/verify`. Sign-in pages and the
  server's home page link to it, where the organization (or the primary organization) has sender codes on.
- **Signed in:** **Sender codes** in the left menu of your account, under **Check a code**. Your own address is filled
  in. You can change it, for example for a shared team address.

Enter the sender's address, your own address, and the code. Capital letters and the dash don't matter.

{{< screenshot name="sender-verify-form" alt="The Verify a sender page with the sender's address, your address and a six-character code filled in" class="max-w-sm" >}}

The answer is one of three:

- **Verified:** the message is from the person shown, with their address, their organization, when the code was made,
  and what it is for. The code is now used up.
- **Already checked:** the code was checked before. A code works once, so someone else has seen it. Don't trust the
  message, and contact the sender another way.
- **Not verified:** the code is wrong, for someone else, withdrawn or run out. The page doesn't say which.

{{< screenshot name="sender-verified" alt="Verified: this message is from Alan Turing, alan@acme.example of Acme Corporation, for a change of bank details, and the code is now used up" class="max-w-sm" >}}

A mistyped address or code uses nothing up. Choose **Try again**, fix it, and check again.

## Good to know

- A code proves the sender meant to contact that address recently, with that note. It doesn't prove the rest of the
  message. Someone who has taken over the sender's account can make codes too, so every code made is recorded.
- Quisora keeps only a hash of the addresses and the code, never the code itself.
- Wrong guesses are limited: 5 an hour for one sender and recipient, and 20 every ten minutes from one address. A
  person can make 60 codes an hour.
- Codes are removed once they run out.

## In the audit log

Sender code events are recorded in the sender's organization.

| Event | When |
| --- | --- |
| `sender_code.create` | A code was made. It records the recipient and the note. |
| `sender_code.revoke` | A code was withdrawn. |
| `sender_code.check` | A code was verified. It records the recipient address given and the client address. |
| `sender_code.recheck` | A used code was checked again. |

Checks that don't verify are counted, not recorded. See [Audit log](/docs/running/audit-log/) for where the events go.
