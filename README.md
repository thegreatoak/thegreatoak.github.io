# thegreatwhiteoak.github.io

The public site for The Great White Oak, served by GitHub Pages from the `main` branch.

Plain HTML with the styles inline. No build step, no dependencies, no framework: a page here
is a file, and editing the file changes the site as soon as it is pushed.

## What is here

| File | Address |
|---|---|
| `index.html` | https://thegreatwhiteoak.github.io |
| `greatcards/privacy.html` | https://thegreatwhiteoak.github.io/greatcards/privacy.html |
| `greatcards/support.html` | https://thegreatwhiteoak.github.io/greatcards/support.html |

Apple requires a privacy policy at a public URL before a TestFlight build can go to external
testers, and a privacy policy and a support URL at App Store submission — which is why this
repository exists. A second app gets its own folder beside `greatcards/`, so that one app's
policy can never quietly become another's.

## Both GreatCards pages are copies

They are written and kept in the GreatCards repository, under `docs/`, next to the code
whose behaviour it describes — so that a change to what the app does and a change to what the
policy claims can be made, and reviewed, together.

**These are the published copies.** When a page changes there, copy it here and push, moving
the "Last updated" date on the policy. Nothing automatic keeps the two in step.
