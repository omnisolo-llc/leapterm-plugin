---
name: leapterm-files
description: Use when inspecting, editing or reviewing files and Git changes in an explicitly selected LeapTerm remote project.
---

# Inspect, edit and verify remote files

Confirm the selected project before accessing it. Use `read_files` and
`search_project_texts` for bounded inspection. Follow returned continuations,
line ranges and revision guards rather than assuming a truncated result is the
whole file. Keep secrets out of explanations and diagnostic output.

For changes, use `apply_text_edits` or `write_project_file` with the full-file
SHA-256 returned by the last read. Use `missing` only to create a file that must
not already exist. A revision conflict means read the current file and reconcile
user changes; never remove the guard or overwrite unseen content.

Give every mutation a fresh request ID for a new intent. When the response is
pending, follow its operation ID using `read_operation` and honor the returned
poll interval. After a timeout, observe the SAME operation. An unknown outcome
is not permission to create a new request ID and repeat the effect.

Review `git_status` and `git_diff_hunks` before and after edits. Preserve unrelated
working-tree and staged changes. Use `git_commit_paths` only when committing is
within the user's request, with explicit paths and the expected HEAD. A request
to edit or review is not permission to push, publish, deploy or force-reset.

Verify actual returned file content and relevant test results. Do not present a
queued edit, an accepted command, or an unrun test as completed work.
