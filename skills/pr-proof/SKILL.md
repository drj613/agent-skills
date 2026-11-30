---
name: pr-proof
description: Capture screenshots and screen recordings of a change running for real, upload them to GitHub, and add them to the PR description. Use for every PR before marking it ready, when the user asks for visual proof, screenshots, or recordings on a PR, or after UI fixes make earlier media out of date.
---

# PR proof

Every PR carries visual proof that the change works in the running app, not just in specs.

## 1. Decide what to show

- **UI change:** one screenshot per changed screen or state (empty, filtered, error), plus a
  recording of each main flow. If the page is responsive, show phone too.
- **No UI change:** show the behavior running for real: the page or API response it affects,
  a console or CLI run, a log line, a job's effect. A screenshot of a passing spec run is the
  last resort, not the default.
- Cover what reviewers will ask about: the spec's scenarios, anything the PR departs from,
  and the fixes from review.

## 2. Capture

- Run the app the project's way (its `run` skill or dev server), with seeded or
  representative data. Sign in as a user who can see the feature.
- Sizes: desktop 1440x900, phone 430x932.
- In T3 Code, use `preview_resize`, `preview_snapshot` with `save: true`, and
  `preview_recording_start`/`preview_recording_stop`. Elsewhere, use `agent-browser`
  (`screenshot`, `record`).
- Look at every image before you use it. If it shows a bug (overflow, cramped spacing,
  wrong state), tell the user and fix it first. Proof that shows a bug is a finding.
- Save everything to `<scratchpad>/media/` with numbered names (`01-list.png`,
  `07-search.mp4`). Retake any media made stale by later fixes.
- Never delete or change real data to stage a shot. If a flow is destructive (delete),
  run it on a throwaway or seeded record.

## 3. Upload to GitHub

GitHub only hosts files that go through its upload widget. Use the `agent-browser` skill's
signed-in Chrome profile:

1. Start a session (see the `agent-browser` skill) and open the PR URL.
2. GitHub creates its file input only when you click the attach button. Capture it:

   ```sh
   agent-browser --session "$S" eval 'const o=HTMLInputElement.prototype.click; HTMLInputElement.prototype.click=function(){ if(this.type==="file"){ this.id="captured-file-input"; this.style.display="none"; if(!this.isConnected) document.body.appendChild(this); return;} return o.call(this)}; "patched"'
   agent-browser --session "$S" snapshot -i   # find "Paste, drop, or click to add files"
   agent-browser --session "$S" click @eN
   agent-browser --session "$S" upload "#captured-file-input" media/*.png media/*.mp4
   agent-browser --session "$S" wait 20000
   agent-browser --session "$S" eval 'document.querySelector("textarea").value'
   ```

3. Copy the `user-attachments` links from that textarea, then clear it
   (`fill @<textarea> ""`). **Never post the comment.**
4. Close the session.

If Chrome is signed out, leave it on the sign-in page and ask the user to sign in.

## 4. Update the PR description

- Save the current body (`gh pr view N --json body -q .body`), keep all of it, and add
  `## Screenshots` and `## Recordings` sections with a short bold caption per item.
- Images: `<img width=... height=... alt=... src=...>`. Phone shots at width 300.
- Videos: put the bare `user-attachments` URL on its own line; GitHub embeds it.
- `gh pr edit N --body-file <file>`, then confirm the count of `user-attachments` links.

## 5. Report

Tell the user what each item shows, anything you retook or left stale and why, and any
bug the proof surfaced. Clean up: stop dev servers and close preview tabs you started.
