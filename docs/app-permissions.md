# What Apps Can Do on Their Own

Apps you install can do work in the background: a money app that syncs your accounts every night, a mail app that scans attachments, a home app that checks your devices. Nobody is signed in while that work runs, so Localitas has to decide what it may touch. This page explains how.

## The short version

- An app can always use **its own things**: the databases and caches it made itself. It needs no permission for those.
- Anything else, an admin opens with a **role**. A role says which apps, and which of their background jobs, may touch what, and how much (view, change, or manage).
- **Your private things need you as well.** An admin's role alone never opens your passwords or your files. You decide by sharing them with **Localitas**. You can stop sharing at any time, and every app loses access at once.

## Roles

An admin manages roles in **Settings › Admin › Roles**. A role has:

- **Who may take it**: apps by name (`money`, or `calendar-*` for every app whose name starts with `calendar-`), and optionally only some of their jobs by name or tag.
- **What it opens**: one line per thing, listed below.
- **A level**: `read`, `write` or `admin`, which says how much the jobs may do to what the role opens.
- **Whether the jobs may work for the people who use the app**, for example to sync each person's accounts as that person.

Before saving, **What would it match?** shows which installed jobs would take the role.

### When an app asks for a role

An app can say what its jobs need. It shows up under **Apps asking for roles** at the top of the same page, with what it would open and how much. Nothing is given until an admin presses **Approve**, which saves a role for that app alone. If the app later asks for something different, the request is marked **changed**, and the app keeps only what was approved until an admin approves again. An app can never ask for your passwords or your files: only you can share those. From the command line: `localitas roles requests` and `localitas roles approve <app> <name>`.

## What a role can open

Each line names one of Localitas's services, or another app:

| Line | Opens |
|------|-------|
| `cache:prices-*` | A cache by name or pattern |
| `database:money:*` | A database by name or pattern |
| `vault:Bank API` | One password-manager credential, **only if its owner shared it with Localitas**. At `write`, the app may also save a new secret into it (a sign-in token that changes each time), only if its owner shared it at write. |
| `files:bob@example.com:/statements` | One folder and everything in it, **only if its owner shared it with Localitas** |
| `files:localitas:/exports` | A folder that belongs to Localitas itself |
| `app:antivirus` | Calling another installed app (`app:homebase-*` for several). An app listing the installed apps sees only itself and the apps its roles open; approving or removing a role changes what it sees at once. |
| `users` | The list of people on your Localitas: names and email addresses, nothing else, and never changed |
| `notify` | Sending a notification to one person or to the admins |

Installing an app never adds new kinds of lines. Apps only ever get what these lines open.

## Sharing your things with Localitas

Your credentials and files are yours. Admins can see that they exist and manage space, but they don't read them. So that an admin cannot hand them to an app either, a job can reach them only when **both** of these are true:

1. an admin's role opens them, and
2. you shared them with **Localitas**.

To share:

- **A credential:** open it in Vault, choose **Share**, then **Localitas**.
- **A folder:** open the folder's **Share** panel and choose **Localitas (apps' jobs an admin's role names)**, with **Can view** or **Can edit**.

The job gets the lower of the two levels. If the role says "change" but you shared the folder to view only, the job can only read it. A file a job creates in your folder is yours.

To take it back, stop sharing with Localitas. Every app's job loses access with its next request.

This is the same rule Amazon S3 uses when one account's role reaches another account's storage: both the role and the owner of the storage must allow it.

## When one app calls another

A role that opens `app:antivirus` lets, say, the mail app send attachments to the antivirus app to scan. The antivirus app is told which app is calling and at what level. It is not told it is you, and it is not told it is Localitas itself. It cannot use what it was told to act as the mail app.

If you build apps, see [How to Create a Custom App](custom-apps.md#when-another-app-calls-yours) for how your app tells these calls apart.

## How long a job can work

A job's permission lasts as long as that run of the job, whether that is a few seconds or several days, and ends the moment the run ends, however it ends. A finished, failed or cancelled run leaves nothing usable behind.

## What is not covered yet

- Folders on attached drives (**Local Folders**, remote and backup drives) can't be opened by a role yet.
- You can share with Localitas as a whole, not with one particular app.
- Apps that Localitas starts in Docker still receive the Mac's own API token. Until that changes, roles limit what an app's background jobs can do with the permission each run receives, not what the app could do with that token.
