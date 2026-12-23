# CEDG partner activities

Interactive, browser-based activities built on the CEDG case study from the Microsoft AI Value Accelerator (AVA). They're designed for in-room sessions where attendees use their own laptop or PC:

- no sign-in and nothing to install
- nothing typed is saved or sent, and closing the page clears it
- no cookies, analytics or calls to other websites

This repo is intended as an example or learning tool.

## What's in this repository

| Path | What it is |
|---|---|
| `index.html` | Landing page that lists the activities |
| `earn-commitment/index.html` | Earn commitment whiteboard activity: *Prepare for your first CEDG executive meeting* |
| `.nojekyll` | Tells GitHub Pages to publish the files exactly as they are |

Each activity is one self-contained HTML file (styles, script and images are inside it). The same file works on the website or downloaded and opened locally. The hosted activity shows a **Download** button; the downloaded copy hides it.

## Publish with GitHub Pages

> Only turn on GitHub Pages after the repository's business and legal review has approved public release. A Pages site is public on the internet even when the repository is private.

1. Add the contents of this package to the root of the repository's default branch through a pull request; another owner approves it before it merges. Keep the files the repository was created with (for example `LICENSE`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`).
2. In the repository, select **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the default branch and the **/ (root)** folder, then select **Save**.
4. The site appears at `https://<organization>.github.io/<repository>/` and the activity at `https://<organization>.github.io/<repository>/earn-commitment/`.

## Update an activity

Replace the HTML file and keep the same file name. Commit it to a new branch and open a pull request; once another owner approves and it's merged, changes can take up to 10 minutes to appear.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.
