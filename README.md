# ED HUMINT issues

This is where to report bugs and ask for features in **ED HUMINT**: the desktop app, the iOS app, and the web app at edh.tacops.io. The source code is not here; this repository only holds issues.

## Before you file

- Search the [open issues](../../issues) first. If yours is already there, add a thumbs-up or a comment with your details instead of a new issue.
- One problem per issue.
- Signed in on edh.tacops.io? The **report** link in the web app sends a report straight to the developer with your app version attached. Either route is fine.

## Filing a good report

Pick the template that fits: **Bug**, **Crash**, **Wrong game data**, or **Feature request**. Fill in the version (desktop: Settings, About; iOS: Settings, Build) and the steps that make it happen.

Attaching a log helps a lot:

- Desktop: `%LOCALAPPDATA%\ED HUMINT\humint.log` (the previous run is `humint.prev.log`).

**Remove anything private before you paste a log**: API keys, Frontier or Inara tokens, email addresses, and your commander name if you'd rather not share it. Issues here are public.

## Security problems

Do not open a public issue for a security vulnerability. Use **Report a vulnerability** on the [Security tab](../../security) of this repository instead; that report is private.

## What happens next

New issues get a `needs-triage` label and are triaged within a day or two. You may be asked for more detail (`needs-info`); issues with no reply after 14 days are closed and can be reopened any time. When a fix ships, the issue says which beta it landed in.
