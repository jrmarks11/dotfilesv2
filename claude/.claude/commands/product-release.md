---
description: Draft a #product-releases post for a shipped change, make a Bitfreighter-branded image with ChatGPT in Chrome, then fill out the Slack form for John to submit
argument-hint: "[PR number | Linear key | description]..., one release per target"
---

Write up a product release for each target in $ARGUMENTS. Nothing is posted until John approves the draft, and John always attaches the image and clicks Submit himself.

## Step 1: gather what shipped

For each target:
- PR number or URL: `gh pr view <n> --json title,body,mergedAt,files`, and read the main changed files.
- Linear key: read the card with the Linear MCP, then find its merged PR with `gh pr list --state merged --search "<key>"`.
- Free text: find the matching merged PR or card. If more than one matches, list them and stop.

Check the merged code on `origin/master`, not the PR description alone. Note anything the release should be honest about, such as who can see the change or where its data goes.

## Step 2: draft the form answers

Read the last 10 posts in #product-releases (channel `C05GPVAQ1T5`) with the Slack MCP for tone. The form has these fields:

```
Which product does this change affect?    EDI | LiveQuote | Both
Is this change customer-facing?           Customer-facing | Internal only
Link to Jira card, if one exists          the Linear card URL
Describe the change and how it benefits users
Screenshot or video demo                  the image from step 3
```

The description is one or two short paragraphs for a non-technical reader, about a 10th-grade reading level. Say what changed and why it helps. Use no file paths or module names and no em dashes.

Print the drafts copy-paste ready. Under them, list anything John should check, such as whether the change is really customer-facing.

## Step 3: make the image with ChatGPT in Chrome

Load the `claude-in-chrome` skill first. Then:

1. Open a new tab on https://chatgpt.com/. If it isn't signed in, stop and ask John to sign in.
2. Send one prompt per image. Two images in one prompt get mixed together. Each prompt says:
   - Match Bitfreighter's branding from https://bitfreighter.com: black, electric green and white, the boxed lowercase "bitfreighter" wordmark in the top left, and clean sans-serif type.
   - Wide 16:9, a friendly robot assistant, subtle trucks and containers in the background.
   - The scene for this release, with at most a few short labels.
   - No other company logos.

   For later images in the same chat, ask for "exactly the same style as the previous image".
3. Image generation takes about 1 to 2 minutes, so wait in 10 second steps. Then zoom in on the result and check that the labels are spelled right.
4. Show John the images and wait for his ok, or for changes to make.

## Step 4: download

Ask John before downloading. Open the image in ChatGPT's viewer and click Download. If a menu appears, pick "Download image", not "Download all images". Confirm the file is in `~/Downloads` with `/bin/ls -lt ~/Downloads | head`.

## Step 5: fill out the Slack form

1. Open https://app.slack.com/client/T011H44Q50D/C05GPVAQ1T5 in the Chrome tab. The `bitfreighter.slack.com` link redirects to the desktop app, so don't use it. If Slack asks for a sign-in, stop and ask John to sign in.
2. Click the green **Product Releases** workflow button at the bottom of the channel.
3. Choose both dropdowns, type the card link, and type the description. Use shift+Return twice between paragraphs.
4. Stop. Slack's **Upload File** button opens the macOS file picker, which you can't drive. Tell John the full path of the image to attach, and that he submits.

Only one form can be open at a time. With several releases, wait for John to say he submitted before opening the next form.

## Step 6: clean up

After John submits each one, move its image to the Trash:

```
osascript -e 'tell application "Finder" to delete POSIX file "<path>"'
```

When all releases are done, close the Chrome tab.
