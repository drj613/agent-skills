---
name: pr-proof
description: Capture screenshots and recordings of a running change, publish them to a dedicated Git branch, and link them in the PR description. Use before marking a PR ready, when asked for visual proof on a PR, or when later fixes make the proof stale.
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
  `preview_recording_start`/`preview_recording_stop`. Elsewhere, use the project's
  capture tools or an available browser automation tool.
- Look at every image before you use it. If it shows a bug (overflow, cramped spacing,
  wrong state), tell the user and fix it first. Proof that shows a bug is a finding.
- Save everything to `<scratchpad>/media/` with numbered names (`01-list.png`,
  `07-search.mp4`). Retake any media made stale by later fixes.
- Never delete or change real data to stage a shot. If a flow is destructive (delete),
  run it on a throwaway or seeded record.

## 3. Publish to a media branch

Use a branch named `pr-proof-<PR number>` in the PR's base repo. For a PR from a
fork, use the fork only if reviewers can read it and its visibility fits the
media. Check the destination before you push.

1. Work in a temporary directory. If the remote branch exists, clone it with
   `git clone --single-branch --branch <branch> <remote-url> <directory>`. If the
   branch is missing, start an empty repo with `git init -b <branch> <directory>`
   and add the destination as `origin`.
2. Copy the reviewed files into `media/`. Trim or compress large recordings before
   committing. Inspect the staged paths and commit only the selected media files.
3. Push with `git push origin HEAD:refs/heads/<branch>`. For retakes, add another
   commit to the same branch. If another push moved the branch, fetch the new tip
   and reapply your changes before pushing again.
4. Use the pushed commit SHA in each `https://github.com/OWNER/REPO/blob/SHA/media/FILE`
   link so it points at the exact capture. Keep the branch on the remote so the
   linked commits stay reachable. [GitHub file permalinks](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)

### Fall back to GitHub attachments

Use the attachment widget if you cannot push to a repo reviewers can read or the
PR needs inline playback. Open the PR in the headed Chrome profile configured by
the `agent-browser` skill. If Chrome is signed out, leave it on the sign-in page
and ask the user to sign in.

1. Drop the selected files into an empty PR comment editor. To automate the file
   picker, capture the input the attach button creates and pass the selected paths:

   ```sh
   agent-browser --session "$S" eval 'const o=HTMLInputElement.prototype.click; HTMLInputElement.prototype.click=function(){ if(this.type==="file"){ this.id="captured-file-input"; this.style.display="none"; if(!this.isConnected) document.body.appendChild(this); return;} return o.call(this)}; "patched"'
   agent-browser --session "$S" snapshot -i   # find "Paste, drop, or click to add files"
   agent-browser --session "$S" click @eN
   agent-browser --session "$S" upload "#captured-file-input" media/01-list.png media/07-search.mp4
   ```

2. Wait for one `user-attachments` link per uploaded file in the editor. Copy the
   links and clear the draft without posting it. Close the session.

## 4. Update the PR description

- Read the current body. Add or update `## Screenshots` and `## Recordings` as
  applicable. Use a short caption per item and preserve the rest of the body.
- Embed screenshots with alt text. Use `<img width="300" ...>` for phone shots.
  For a branch image in the PR's repo, use
  `../blob/SHA/media/FILE.png?raw=true` as the image source. For an image in a
  different repo, use its GitHub blob URL with `?raw=true`. If the inline image
  fails, link to the file page. [GitHub image syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images)
- Link branch recordings to their GitHub file pages with descriptive link text.
  For a video uploaded through the attachment widget, put its `user-attachments`
  URL on a line by itself for inline playback.
- Use the available PR tools to save the body, or use `gh pr edit N --body-file <file>`.
  Read back the updated body and check that each link resolves for reviewers.

## 5. Report

Tell the user what each item shows, anything you retook or left stale and why, and any
bug the proof surfaced. Clean up: stop dev servers and close preview tabs you started.
