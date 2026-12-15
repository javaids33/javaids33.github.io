# javaids33.github.io

The public website for **Juno by OpenChat**, an iPhone app. It is a plain static site: HTML and one CSS file. No trackers, no analytics, no cookies, no external scripts. Only the invite page (`juno/join/`) uses a few lines of inline JavaScript, and it sends nothing anywhere.

- App Store: <https://apps.apple.com/app/id6847380358> (live after the app is released)
- Privacy: `privacy.html`. Support: `support.html`. Contact: [GitHub Issues](https://github.com/javaids33/javaids33.github.io/issues).
- The app is built on the OpenChat framework. The app's source is **private for now**; the framework may be open-sourced later. This repo holds only the website.

## Pages

| Path | What it is |
|---|---|
| `index.html` | What Juno is, and the Get Juno button |
| `privacy.html` | Privacy policy (effective December 15, 2026) |
| `support.html` | Help, invites, leaving chats, reporting, FAQ |
| `juno/join/index.html` | Invite landing page for people without the app |
| `.well-known/apple-app-site-association` | Lets iOS open invite links straight in the app |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll, so `.well-known` is served |

## How invite links work

Invites link to `https://javaids33.github.io/juno/join/#<urlencoded iCloud share URL>`.

- With Juno installed, iOS sees that the link matches the app's associated domain and opens the app directly (a universal link).
- Without it, the page opens. It says "You're invited to a chat on Juno" and has a Get Juno button, plus an "I have Juno, open the invite" button.
- The iCloud share URL is in the fragment (after `#`). Browsers never send the fragment to a server, so this site never receives it.
- The button only navigates if the decoded URL is `https`, the host is exactly `www.icloud.com`, and the path starts with `/share/`. Anything else shows "This invite link looks broken". This stops the page being used as an open redirect.

## The apple-app-site-association file

`.well-known/apple-app-site-association` has no file extension and is JSON. It lists two app IDs (the App Store app and the demo build, both on team `4ZF738PQ93`) and one component, `/juno/join/*`. Apple's rules: it must be served over HTTPS at `/.well-known/apple-app-site-association` on the domain, with no redirect, and the app needs the matching Associated Domains entitlement (`applinks:javaids33.github.io`). See [Supporting associated domains](https://sosumi.ai/documentation/xcode/supporting-associated-domains).

GitHub Pages serves a file with no extension as `application/octet-stream`. Whether iOS accepts that is **not verified**: check with `curl -sI https://javaids33.github.io/.well-known/apple-app-site-association` after publishing, and test a link on a real iPhone. If it fails, the fallback is a host that lets you set `Content-Type: application/json`.

The `.nojekyll` file matters: without it, Jekyll skips folders that start with a dot, and the file would return 404.

## Publishing

1. Create the **public** repo `javaids33/javaids33.github.io`.
2. Copy the contents of this folder to its root (including the dot files), commit, push to `main`.
3. Repo Settings, Pages: deploy from branch `main`, root folder.
4. Check that these return 200 with `curl -sIL`: `/`, `/privacy.html`, `/support.html`, `/juno/join/`, `/.well-known/apple-app-site-association`.

The source of the policy and support text is `AppStore/privacy-policy.md` and `AppStore/support-page.md` in the private app repo. The HTML here is generated from them. Keep them in step.
