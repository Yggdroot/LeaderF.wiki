Git and Vim are both powerful productivity tools for developers. However, when working inside Vim, frequently switching to the terminal to run Git commands (such as `git status`, `git add -p`, `git commit`) can interrupt your flow and break your focus.

With [LeaderF](https://github.com/Yggdroot/LeaderF)’s built-in Git integration, you can bring the entire Git workflow directly into Vim and significantly improve your efficiency.

This article focuses on one core command:

    :Leaderf git status

# Viewing Current Git Status

Run the command above in Vim to open the following view:
<img alt="status1" src="https://github.com/user-attachments/assets/979e28e1-c199-4179-a249-998335234bc3" />


The screen is divided into two main panels:

## Navigation Panel (Left)

The left side is the **Navigation Panel**, which displays the output of `git status` in a tree structure, grouped by file state:

* **Staged Changes**: Files already staged (ready to commit)
* **Unstaged Changes**: Modified files not yet staged
* **Untracked Files**: Files not tracked by Git

## Diff View Panel (Right)

The right side is the **Diff View Panel**, which shows detailed changes of the selected file. It supports two modes:

* **Unified Diff View**

<img alt="status2" src="https://github.com/user-attachments/assets/46ebe545-20b1-499e-8ce2-18ef99130da4" />

Provides character-wise diff highlighting, making differences more precise and visually clear. Traditional `git diff` does not highlight character-wise changes.

* **Side-by-Side Diff View**

<img alt="status3" src="https://github.com/user-attachments/assets/8a47bb42-7b3d-4972-8014-b7ac991c2119" />

Advantage: More intuitive for comparing code differences line by line.

# How They Work Together

* The left panel handles **file selection and state management**
* The right panel handles **diff visualization and fine-grained operations**

Together, they form a smooth and efficient Git workflow inside Vim.

# File-Level Operations

In the Navigation Panel, you can perform the following operations:

|Key|Action|Description|
|:-|:-|:-|
|`s`|Stage / Unstage file|On an unstaged file → move it to staged; on a staged file → move it back to unstaged|
|`d`|Discard changes|Discard file changes (with confirmation)|
|`D`|Force discard|Discard changes without confirmation (use with caution)|
|`r`|Refresh|Refresh the file tree when Git status changes externally|
|`Enter` / `o`|Open diff view|View detailed changes of the file|

**Notes:**

* `s`, `d`, `D` also work on directories (including the repository root)
* Running `d` or `D` on **Untracked Files** will delete the file
* Press `F1` in the panel to view more shortcuts

# Hunk-Level Operations

In the Diff View, you can operate on individual hunks (code blocks):

|Key|Action|Description|
|:-|:-|:-|
|`s`|Stage/Unstage current hunk|Move current hunk between staged and unstaged|
|`S`|Stage/Unstage all hunks|Apply operation to all hunks in the file|
|`d`|Discard current hunk|Discard changes in current hunk (with confirmation)|
|`D`|Force discard current hunk|Discard without confirmation (use with caution)|
|`]c`|Next hunk|Jump to next hunk|
|`[c`|Previous hunk|Jump to previous hunk|

# Additional Shortcuts

|Key|Action|Description|
|:-|:-|:-|
|`<`|Back to Navigation Panel|Reopen if closed and jump to current file|
|`Enter`|Open file|Jump to file for editing|

# Key Mapping Configuration

    let g:Lf_GitKeyMap = {
                \ 'previous_change': '[c',
                \ 'next_change': ']c',
                \ 'edit_file': '<CR>',
                \ 'open_navigation': '<',
                \ 'stage_unstage_hunk': 's',
                \ 'stage_unstage_all_hunk': 'S',
                \ 'discard_hunk': 'd',
                \ 'discard_hunk_no_prompt': 'D',
                \ }

# Committing Changes

<img alt="status4" src="https://github.com/user-attachments/assets/ff60f432-5bcf-4fe1-83b0-0d0c0e807eab" />

Once you have staged the desired changes in the Navigation Panel:

1. Press `c` to start committing
2. A new window opens for writing the commit message
3. Enter your message
4. Save and close the window
5. The commit is completed

To cancel the commit, simply clear the message and close the window.

# Example Workflow

## Scenario: Fix a bug and add a new feature

1. **Check status**
2. **Review changes**
   * Open `bug_fix.py`
   * Use `]c` to navigate hunks
   * Identify bug fix vs debug code
3. **Stage selectively**
   * Press `s` on bug fix hunks
   * Leave debug code unstaged
4. **Handle new feature**
   * Press `<` to return
   * Open `new_feature.py`
   * Press `S` to stage all hunks
5. **Commit**
   * Press `c`
   * Enter message:
   * "Fix login validation bug and add search feature"
   * Save and exit

Everything is done inside Vim without breaking context.

# Why This Workflow is Better

## Compared to CLI

|Operation|CLI|LeaderF|
|:-|:-|:-|
|View status|`git status` (plain text)|Visual file tree|
|Partial staging|`git add -p`|Press `s`|
|Discard changes|manual commands|`d` / `D`|
|Navigate changes|manual scrolling|`]c` / `[c`|

# Summary

With `Leaderf git status`, you get a complete Git workflow inside Vim:

* Visual Git status
* File-level staging/unstaging
* Hunk-level fine control
* Quick discard
* Seamless commit workflow

All without leaving Vim.

# Configuration Example

    nnoremap <leader>gs :<C-U>Leaderf git status<CR>