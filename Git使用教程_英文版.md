# Git Usage Tutorial (Complete Version for Zero Basis)

## Guide

 Git is a tool for "taking historical photos of files". It records each save as a traceable, retrievable and shareable record, preventing one person from losing the file and multiple people from overwriting each other's achievements.

 This tutorial starts with "What is a file, what is a folder, and how to open a black command line window", and does not preset any computer basics. Each command is provided with its complete writing method, word-for-word explanation and expected output. Operations involving risks will clearly indicate the consequences and fallback options. After reading it and practicing it once as per Appendix A.3, you can independently complete local version management, upload the project to the Internet, retrieve the project from the Internet, and modify and merge on branches.

**Table 0-1: Things That Can Be Accomplished After learning**

| Scene | Corresponding ability | Main command |
|------|----------|----------|
| One person writes documents, does homework and writes code | Save historical versions and return to the appearance of any day at any time | `git init `, ` git add `, ` git commit `, ` git log` |
| I want to go back on my word when I've messed things up | Discard changes, undo submissions, and retrieve mistakenly deleted submissions | `git restore `, ` git revert `, ` git reflog` |
| Change the computer or hand it over to someone else | Upload the project to the website and retrieve it on another computer | `git remote add `, ` git push `, ` git clone` |
| Two people are modifying one project at the same time | Open a branch for each, make the changes and merge them, and handle the conflicts | `git branch `, ` git switch `, ` git merge` |
| Don't want to type commands | Do the same thing using a graphical window | GitHub Desktop, VS Code source code management |

### How to read this tutorial

1. **Read in order. Don't skip.** The first part is about computer basics. Skipping it will cause you to get stuck at the "path" and "Command line" sections.
2. **Commands must be typed word for word.** The number of Spaces, short hyphens, and capitalization all affect the result.`git status ` with`git status ` The effect is the same, but`Git Status` An error will be reported.
3. **In the code block `$` It's not a character to be entered.** It merely indicates "this line is a command", but in reality, it only needs to be entered `$` The following content. It will not appear in PowerShell or CMD of Windows `$` For the prompt, just type the command body directly.
4. **Create a practice folder first and then try.** Don't try it for the first time in the folder where important materials are stored `reset` or `clean`. Appendix A.3 provides A safe practice route, which is completed throughout in a separate temporary directory.
5. **When you can't understand the error, run first `git status`.** It almost always explains what the current state is and what to do next. The eighth article provides a detailed comparison of each item.

 ---

# The first article starts with getting to know computers and documents

## 1.1 Files, Folders and suffixes

All the data in the computer is stored in the form of "files". The file has a name. The part after the dot in the last paragraph of the name is called **Suffix name** (Also known as an extension), it prompts the computer which program to use to open it.

**Table 1-1 Common File Suffixes**

| Suffix name | Type | Common uses |
|--------|------|----------|
| `.txt` | Plain text file | Notepad, explanatory text, and Git often use it for practice |
| `.md` | Markdown plain text | This tutorial is a document with simple layout markers `.md`"File |
| `.py` | Plain text code | Python program source code |
| `.docx` | Binary document | In a Word document, Git cannot see the changes line by line |
| `.jpg ` / `.png` | Binary image | Photos and screenshots, Git can save but cannot show "which transaction was changed" |
| `.zip` | Compressed package | The packaged files will change as a whole every time they are modified |
| `.git` | Special folder | The place where Git stores all history records. Do not manually delete or modify them |

**Folder** Also known as a directory, it is used to store files and other folders, forming a layer-by-layer structure, similar to real-life filing cabinets, filing boxes, and paper. Windows hides the suffix by default, which is easy to handle `Note.txt` As `Notes` It is also more difficult to discover `Note.txt.docx` This kind of misnaming; Check "File Extension" in the "View" section of File Explorer to display it.

Git pair **Plain text file** Most effective: It can precisely record which rows are added, which rows are deleted, and who made the changes when. For binary files such as images, Word documents, and compressed packages, Git can only save "the entire copy has been replaced with a new one", and it is unable to display line-level differences or merge the modifications made by two people.

## 1.2 Path: Where exactly is the file placed

**"Path"** It is the complete address of a document in the computer, with the location written in descending order like a mailing address.

- Windows example `D:\workplace\md\Git Usage Tutorial.md.` At the beginning `D:` It's called a "pan symbol", a backslash `\` Separate folders at all levels.
- macOS/Linux example:`/Users/Alice/Documents/note.txt ` At the beginning`/` It represents the topmost layer of the entire computer, a forward slash `/` Separate folders at all levels.
- **The current folder** It is called "Current directory" or "working directory", in English "Working Directory". All relative paths in the command line are calculated from here.
- `.` Represent the current directory itself `..` Represent the upper-level directory `~` The home folder representing the current user (Windows)`C:\Users\ username ` macOS`/Users/ username`).

When there are Spaces or Chinese characters in the path, the command line is prone to split it into two segments and report an error. The solution is to add double English quotation marks, for example `cd "D:\ My Folder"`. For the beginner stage, it is recommended that the practice table of contents only use English letters, numbers and underscores, such as ` git_practice`.

## 1.3 What is the command line and how to open it

**Command line** (terminal/shell/terminal) is a window for giving instructions through text, without buttons or ICONS. It is more direct than mouse clicks and is also the common operation method for all Git tutorials.

**Table 1-2 Methods to Open the Terminal**

| System | Operation steps | Explanation |
|------|----------|------|
| Windows 10/11 | According to the `Win + S` Input `PowerShell` Press Enter | PowerShell is recommended. You can also input `cmd` Open the old version of the Command Prompt |
| Windows File Explorer | Enter the target folder and type in the address bar `powershell` Then press Enter | After opening, it is directly located in this folder, eliminating the need to switch directories |
| macOS | According to the `Command + Space` Input `Terminal` Press Enter (Terminal) | You can also search for "Terminal" in Spotlight. |
| Linux | According to the `Ctrl + Alt + T` | It is compatible with most distributions |

After opening it, you will see a prompt line, waiting for the input command. Windows PowerShell is usually like this `PS C:\Users\Alice>`; macOS usually looks like ` Alice@Mac ~ %`. After each command is typed, press Enter to execute it. A new prompt will appear after execution.

## 1.4 Three of the most basic command-line operations

**Table 1-3 Directory Operation Commands**

| Purpose | Windows PowerShell / CMD | macOS / Linux | Explanation |
|------|--------------------------|---------------|------|
| Show where it is currently | `pwd `(PowerShell) or` cd` (CMD) | `pwd` | Output the complete path |
| List the current file | `dir` | `ls` | add `-a` Hidden files (including) can be seen `.git`) |
| Enter the folder | `cd git_practice` | `cd git_practice` | Use it back to the previous level `cd..` |
| Return to the main folder | `cd ~` | `cd ~` | Both platforms support it |
| Create a new folder | `mkdir git_practice` | `mkdir git_practice` | The name should not have Spaces |
| Create a new empty file | `New-Item note.txt `(PowerShell) or` type nul > note.txt` (CMD) | `touch note.txt` | After it is built, you can fill in the content with Notepad or an editor |

 A complete snippet (Windows PowerShell example, line by line input):

```powershell
# Enter line by line in sequence. Press Enter after each line is typed
cd ~
mkdir git_practice
cd git_practice
pwd
dir
```

After execution `pwd` Display similar `C:\Users\Alice\git_practice`, ` dir `Display an empty directory. If the prompt "The item cannot be recognized as a cmdlet" appears, it is mostly because the command was typed incorrectly or the macOS '` ls `, ` touch` It was used in PowerShell.

## 1.5 How to Read Code Blocks: Line by line, Optional, and the entire script

 The code blocks in this tutorial are divided into three categories, and their execution methods are different. Before starting to act, first read the comment on the first line within the block or the explanation before the block:

1. **Line-by-line execution type ** Each line within a block is an independent command. After typing a line, press Enter and wait for it to finish before typing the next line. **Don't input multiple lines as a whole simultaneously** Don't keep writing "Modify file..." Skip the manual steps and just type down in the "Web Operations" section.
2. **Choose any type** If several commands within a block address different situations of the same matter (such as the writing styles of Windows and macOS, safe deletion and forced deletion), only execute the one that suits your situation, and do not execute the others.
3. **The entire script type** Only Appendix A.3 is marked `set -e` The practice script can be copied and pasted as a whole and run once. The remaining command-line code blocks shall be executed line by line or one of the first two types.

Judgment skill: See `# Enter line by line in sequence` It's the first category, seeing `# Choose any one` It is the second category; The process blocks without comments have been split into numbered steps, and each step is assigned to a separate code block.

## 1.6 Plain Text, Encoding and Editor

Git records text content. Saved in Word `.docx` In addition to text, it also contains fonts, layouts, and compressed data. Git cannot compare them line by line. while `.txt`, `.md `, `.py` This type of plain text file only stores the characters themselves, and Git can record the changes line by line.

**"Coding ** It is a rule for storing characters as bytes. Chinese characters have undergone encodings such as GBK and UTF-8. In the early days, Windows Notepad defaulted to ANSI/GBK, which often led to garbled characters for the same Chinese document on different computers. Now it is uniformly used** UTF-8 ** It is a universal code for web pages and open-source projects.

 It is recommended to use an editor that supports UTF-8 when writing Git practice files:

- **Visual Studio Code (VS Code) ** Free. You can view and switch UTF-8 at the lower right corner. It has a built-in Git graphical interface.
- **Windows Notepad ** Windows 10/11 now supports UTF-8. When saving, make sure the encoding is "UTF-8". Do not select "UTF-8 with BOM" (BOM will have an invisible character at the beginning of the file, and a few scripts may cause errors).
- **macOS text editing ** In "Preferences → Open & Save", select "Plain Text" and UTF-8.

**Don't** Write the plain text source code or notes that Git needs to track in Word or WPS. To manage Word documents, you can also use Git, but it can only obtain the "overall version of the file", not the line-by-line differences.

 ---

# Article 2: What is Git and How to Install It

## 2.1 File Management without Git

 Many people keep their versions by copying folders.

```text
Report.docx
Report_Completed the revision.docx
Report_Final version.docx
Report_Final version2.docx
Report_The real final version.docx
Report_This time it won't be changed.docx
```

 There are four layers of problems: First, it is not known which version is the latest; The second is that I don't know exactly what has been changed between the two versions. Thirdly, if two people modify a document simultaneously, they can only do so by sending it to each other via wechat and manually piecing it together. The fourth is that it cannot be retrieved after being accidentally deleted or overwritten.

 Git replaces this matter with a unified mechanism: every time a "version" is intentionally saved, it clearly states what has been changed, when it was changed, and who made the changes. All history is completely preserved and any version can be retrieved. The changes made by multiple people can be merged according to the rules.

**Table 2-1 Comparison between Copied Folders and Git**

| "Dimension" | Manually copy the folder | Git |
|------|----------------|-----|
| Version naming | Relying on people to think of names can easily lead to confusion | Automatically numbered, with submission information and timestamp attached |
| "Difference View | Open each file one by one and compare them with the naked eye | One command lists each added or deleted line |
| "Back" | Find the old file and manually overwrite it | A command returns to any commit |
| Multi-person collaboration | Mutual file transfer and manual merging | Branches and mergers, conflicts are clearly marked |
| Storage space | Each edition is a complete copy | Only the changed parts and compressed snapshots are stored |
| Error cost | It is often impossible to restore after being covered | As long as it has been submitted, it can usually be retrieved from the history |

## 2.2 Three core concepts: Repository, Commit, snapshot

- **Warehouse** repository (abbreviated as repo): A folder managed by Git. There is a hidden one inside `.git` Subfolders, where all historical records are placed. Delete `.git` This folder only contains ordinary files and is no longer a repository.
- **Submit**(commit): A "formal save" action, equivalent to pressing the confirmation shutter once. Each submission generates a unique number (40-digit hexadecimal string, such as.`a3f9c2e...` For daily use, only the first 7 to 8 digits should be used, along with the submission instructions.
- **Snapshot** (snapshot): Git records the current state of the entire project at the time of submission. The unchanged parts of the file are directly retained from the previous one, and only the changed content is saved, so it is both fast and space-saving.

 Think of Git as a "photo album with a timeline" : not taking a photo of each page, but taking a photo of the "current complete state of the entire album". When you turn to any one of them, the booklet reverts to what it was that day.

## 2.3 Installing Git

**Table 2-2 Installation Methods of Each System**

| System | Method | Key point |
|------|------|--------|
| Windows | Download the Git for Windows installation package (git-scm.com), and double-click the default option to install | The installer comes with Git Bash and allows you to "Next" all the way. The editor can be selected as VS Code or the default Vim |
| macOS | Install Xcode Command Line Tools: Terminal Input `xcode-select --install` Then confirm as prompted | Or execute it using Homebrew `brew install git` |
| Linux (Debian/Ubuntu) | `sudo apt update && sudo apt install git` | Administrator privileges are required. |
| Linux (Fedora) | `sudo dnf install git` | Administrator privileges are required. |

After installation is completed **Close the old terminal and open a new window** Input:

```bash
git --version
```

"See `git version 2.x.x` Installation is successful if it is (or higher). If the prompt "Not an internal or external command" appears, check whether the installation is complete and whether the terminal has been reopened. On Windows, you can restart your computer once to make the environment variables take effect.

## 2.4 Identity Settings before the first use

 Git will write "Who committed" in each commit. After the first installation, you need to tell it your name and email. Just set it once, and it will take effect globally afterwards

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git config --global user.name "Zhang San"
git config --global user.email "zhangsan@example.com"
git config --global init.defaultBranch main
```

 Explain each point one by one

- `git config `: Modify Git configuration;`--global ` It indicates that it takes effect on all repositories on this computer. "Remove"`--global` Then it only takes effect for the current warehouse.
- `user.name` Display the name, which can be in Chinese or pinyin. Just write your real and recognizable name.
- `user.email` The email address does not have to be the same as the online account, but it is recommended to be the same as the registered email address on the hosting platform to facilitate the attribution of contribution records.
- `init.defaultBranch main ` When creating a new warehouse, the default branch is called`main` It is consistent with the current mainstream platforms.

 Set two more options to reduce cross-platform troubles:

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git config --global core.quotepath false
git config --global core.autocrlf input
```

`core.quotepath false ` Make the Chinese file names display normally in the output instead of escaping as garbled characters.`core.autocrlf input ` Reduce the false alarm of the entire file being "modified" caused by the difference in line breaks between Windows and macOS/Linux (Windows users can also use it if collaborating with a pure Windows team)`true `; For macOS/Linux` input` That's it.

 View the currently effective configuration

```bash
git config --global --list
```

## 2.5 Three areas and four states

 This is the most crucial picture in the entire piece. Git divides a single save into three locations:

```text
Your folder               Temporary storage Area (List to be submitted)           Version repository (historical archive
┌──────────────┐        ┌──────────────┐           ┌──────────────┐
│ Work area        │  add   │  Stage/Index │  commit   │  .git History    │
│ A directly edited file │ ─────► │ Selected changes    │ ────────► │ Submit one by one    │
└──────────────┘        └──────────────┘           └──────────────┘
      ◄──────────────── restore ────────────────────────┘
```

**Table 2-3 Three regions and Corresponding Commands**

| "Region | English | A common explanation | Command for entry and exit |
|------|------|----------|----------|
| Work area | working tree | The contents of the folder that you can see with your eyes and directly modify by the editor | Edit the file and it will change |
| Temporary storage area | staging area / index | The "to-do list" before submission only includes the changes that you want to archive this time | `git add ` Put in;`git restore --staged` Withdraw |
| Version repository | repository / `.git` | Permanent historical archives are kept according to the submission numbers | `git commit ` Write;`git restore` Retrieve |

 The document thus presents four states:

1. **untracked** This is a new file. Git has never seen it before and it has not yet been incorporated into management.
2. **modified** It was submitted before, but now the content has changed and it hasn't been put into the temporary storage area yet.
3. **staged**"Modified"`git add` Waiting for submission.
4. **committed** The changes have been saved to the version repository, and the workspace is consistent with the history at this time `git status` Show that the workspace is clean (nothing to commit).

Why is there an extra temporary storage area in the middle? Because it is possible to "modify five files, but only archive two of them this time", and leave the rest for the next submission. It is also convenient for use before submission `git diff --staged` Check again exactly what needs to be saved.

 ---

# The third one is submitted locally for the first time

## Introduction Three

The following is a complete link to save the first file into Git. Please strictly follow the sequence and use each step `git status` Observe the changes.

## 3.1 Create an exercise directory and initialize it

```bash
# Enter line by line in sequence. Press Enter after each line is typed
cd ~
mkdir git_practice
cd git_practice
git init
```

`git init ` Output similar`Initialized empty Git repository in C:/Users/Alice/git_practice/.git/`. It creates a hidden one in the current directory `.git` The folder. From now on, this place is the warehouse.

View hidden folders: For Windows PowerShell `dir -Force` or `dir -Hidden` For macOS/Linux `ls -a` All can be seen `.git`. **Do not delete or rename manually `.git`.**

if `git status`"Display ` On branch master`This indicates that the default branch Settings for 2.4 have not been made, or an older version has been installed. Make-up run ` git config --global init.defaultBranch main`Later, it will be used for building new warehouses ` git init -b main` Just explicitly specify the branch name, which does not affect the existing repository.

If the directory has already been initialized, then execute `git init` The history will not be corrupted. It will only prompt "Reinitialized existing Git repository".

## 3.2 Check Status:`git status`

```bash
git status
```

 The output of the empty warehouse is roughly as follows:

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Among them `On branch main` Describe the current situation `main` Branch;`No commits yet` It indicates that no submission has been made yet.

Use the editor `git_practice` Newly built in China `note.txt` The content consists of two lines of Chinese:

```text
Start learning today. Git.
The first line of practice content.
```

Run again `git status` :

```text
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        note.txt

nothing added to commit but untracked files present (use "git add" to track)
```

`Untracked files ` It appears under "(Untracked File)"`note.txt` It indicates that Git has discovered it, but it has not yet been included in version management.

## 3.3 Add a temporary storage area:`git add`

```bash
git add note.txt
```

Take another look `git status` :

```text
On branch main
No commits yet
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   note.txt
```

`Changes to be committed` It indicates that the file is in the temporary storage area, waiting to be submitted. Common variants

| Writing style | Function |
|------|------|
| `git add note.txt` | Only add the specified file |
| `git add.` | Add all changes within the current directory and its subdirectories (most commonly used, needs to be configured first.`.gitignore`) |
| `git add -A` | Add all changes in the entire repository, including deleted files |
| `git add *.md` | Add all `.md` The final file |

**Table 3-1 `git status` Common Output Interpretation**

| Output fragment | Meaning | Next step |
|----------|------|--------|
| `Untracked files:` | There are new files that have not been tracked | `git add file name` |
| `Changes not staged for commit:` | The tracked file has been modified and is not placed in the temporary storage area | `git add file name ` or`git restore file name` |
| `Changes to be committed:` | The changes are already in the temporary storage area | `git commit -m "Instructions"` |
| `nothing to commit, working tree clean` | No pending changes to be submitted | No operation required |

## 3.4 Submission:`git commit`

```bash
git commit -m "First submission: New note.txt"
```

`-m` The following is the explanatory text for this submission, enclosed in double English quotation marks. Successful output is similar

```text
[main (root-commit) 4b12a9c] First submission: New note.txt
 1 file changed, 2 insertions(+)
 create mode 100644 note.txt
```

Among them `4b12a9c` It is the first 7 digits of the submission number;`1 file changed, 2 insertions(+)` Indicates a change in one file and the addition of two new lines.

If executed `git commit` I forgot to write it.`-m ` Git will open a text editor, wait for the input instructions and save to exit. Beginners often get stuck here. According to the`Ctrl + C ` Use it again after exiting`git commit -m "..."` That's it. If an empty statement has been mistakenly submitted, use the one in the fourth article `git commit --amend -m "Correct instructions"` Supplement and revise.

## 3.5 View History:`git log`

```bash
git log
```

The output includes the submission number, author, date and description. According to the `q` Exit pagination display. Two more concise ways of writing:

```bash
# Choose either of the two writing methods to execute
git log --oneline
git log --oneline --graph --decorate
```

`--oneline ` Each submission should be pressed into a single line.`--graph ` Draw forked lines when there are multiple branches;`--decorate` Display the branch and tag names.

## 3.6 Modify the file, understand the differences, and resubmit

Use the editor `note.txt` Change to:

```text
Start learning today. Git.
The first line of practice content.
Add a third line: You can still make changes after submission.
```

 First, check the differences that haven't been temporarily saved:

```bash
git diff
```

In output `-` The beginning is the deleted line.`+` The beginning is a newly added line, the head of the line `@@` It's a location prompt. At this moment `git status`"Display ` Changes not staged for commit`.

 Then execute in sequence:

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git add note.txt
git diff --staged
git commit -m "Supplement the explanation in the third line"
git log --oneline
```

There are two submissions in history now, and the latter one comes first.`git diff ` Look at the difference between the "work area and the temporary storage area"`git diff --staged ` Look at the difference between "temporary storage area" and "Last Submission"`git show commit number` Check exactly what was changed in a certain submission.

## 3.7 How to write the submitted information

 A good submission note enables the self three months later to understand the motivation at that time at a glance. The conventional format is "Type: Brief Description", controlled within 50 words:

| Type | Purpose | Example |
|------|------|------|
| `feat` | New features or content | `feat: Added practice questions for Chapter Two` |
| `fix` | Fix the error | `fix: Correct the misalignment of column numbers in the table` |
| `docs` | Only modify the document | `docs: Supplementary installation frequently Asked questions` |
| `style` | Layout, Spaces, and format remain unchanged in meaning | `style: Unify the title hierarchy` |
| `refactor` | Structural adjustment, but unchanged behavior | `refactor: Split configuration function` |
| `chore` | Miscellaneous maintenance | `chore: Update the ignore rule` |

 Avoid uninformative descriptions such as "Changed a bit", "asdf", or "updated file". Each submission only focuses on one related task. When there are significant changes, it should be split into multiple submissions. This way, when you roll back, you won't accidentally damage other content.

 ---

# Part IV: Withdrawal and Regret Medicine

 Half of the value of Git lies in its ability to "allow for regret". Different regrets correspond to different commands. Selecting the wrong one may permanently discard the changes that haven't been saved yet. Therefore, first make sure to check which area the changes are currently in.

## 4.1 Discard the modifications that have not been temporarily stored in the workspace

 The file has been messed up. I want to restore it to the state it was in when it was last submitted or temporarily saved

```bash
# Choose any one of the purposes to execute. Do not type both at the same time
git restore note.txt
git restore .
```

`git restore note.txt ` Only restore the specified file;`git restore.` Restore all unsaved changes to all tracked files in the current directory. **This order is irrevocable** Unsubmitted content, once overwritten, cannot be retrieved. Use it before execution `git diff` Make sure those changes are indeed unnecessary.

It was common in old tutorials `git checkout -- note.txt` The functions are the same; The new version recommends one with more explicit semantics `git restore`.

## 4.2 Remove the files from the temporary storage area

Already `git add` I did, but I regretted it and didn't want to submit this time

```bash
# Choose any one of the purposes to execute. Do not type both at the same time
git restore --staged note.txt
git restore --staged .
```

It only clears the temporary storage area back to the working area. **The content you wrote in the file will not be deleted**; The file is still in the "Modified" status. The equivalent old way of writing is `git reset HEAD note.txt`.

A boundary case: warehouse **No submissions have been made yet** At that time `git restore --staged` It will be because it cannot be found `HEAD` And report `fatal: could not resolve 'HEAD'`. At this point, change to ` git rm --cached note.txt`(Also, only remove the temporary storage area and retain the disk files), or make a commit first before using ` restore`.

## 4.3 Modify the last submission

 I just submitted it and found that the instructions were wrongly typed and one file was missing

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git add Missing documents.txt
git commit --amend -m "Revised submission instructions"
```

`--amend` Instead of adding a new submission, the new content is merged into the last submission and a new submission number is generated. Rule: Only used for the last submission of "not yet pushed online" and "Only used by yourself". If you have already pushed it to someone else and then amend it, it will make their history not match yours.

## 4.4 Rollback to History Commit:`git reset` Three modes

 First, take the submission number

```bash
git log --oneline
```

 Suppose the output is:

```text
c3f9a1b The third submission
b2e8d4c The second submission
a1b2c3d The first submission
```

I want to return the project to `b2e8d4c` There are three intensities:

**Table 4-1 `git reset` Comparison of the three modes**

| "Mode" | Repository history | Temporary storage area | Workspace file | Applicable scenarios |
|------|------------|--------|------------|----------|
| `git reset --soft b2e8d4c` | Go back to the target submission | Retain subsequent changes (temporarily saved) | Completely still | Undo the recent submissions, but reorganize the changes and resubmit |
| `git reset --mixed b2e8d4c`(Default | Go back to the target submission | Clear and change the changes back to not temporarily stored | Completely still | Unsubmit and reselect the content you want to submit |
| `git reset --hard b2e8d4c` | Go back to the target submission | Clear | Force the content to be changed back to the one submitted by the target | It is the most risky to completely discard all subsequent changes |

`--hard ` It will overwrite the unsubmitted changes in the workspace and these changes **It does not enter history and cannot be retrieved through reflog**. Be sure to do so before execution`git status` When necessary, copy important changes to another place for backup.

## 4.5 Retrieve the "Unreturned" submission:`git reflog`

`git reset --hard` If you regret it later, as long as you have submitted it before, you can still get it back

```bash
git reflog
```

`reflog ` Record every movement of the HEAD pointer, including being`reset` The lost submission number. After finding the target number:

```bash
git reset --hard c3f9a1b
```

The project has resumed `c3f9a1b` At that moment. Attention `reflog` Only record local operations. Unsubmitted content is not included. Even if the local warehouse is completely deleted or exceeds the cleanup cycle (default approximately 90 days), it cannot be restored by it.

## 4.6 Safely Undo an old Commit:`git revert`

If the submission has already been pushed online and others may have used it, do not rewrite the history.`reset `/` amend` Instead, it can be undone by "submitting another reverse change" :

```bash
git revert c3f9a1b
```

Git will automatically generate a new commit whose content exactly offsets each other `c3f9a1b` The changes; The original submission is still in history, so team collaboration will not be disrupted. If a conflict occurs during automatic cancellation, handle it according to the conflict steps in Article 6 and then execute `git revert --continue` Or `git revert --abort` Give up.

## 4.7 Ignore files:`.gitignore`

Some files should not be stored in the repository: temporary files, caches, logs, compiled products, local-specific configurations, and configuration files with passwords. Create a new one in the root directory of the warehouse `.gitignore` (Note the dot at the beginning. File names have no suffix.) One rule per line:

```gitignore
# This is a note, starting with a hash symbol
*.log
*.tmp
__pycache__/
.DS_Store
Thumbs.db
.env
build/
dist/
```

**Table 4-2 `.gitignore` Common rule writing methods**

| Writing style | Meaning |
|------|------|
| `*.log` | Ignore all in any directory `.log` The final file |
| `!important.log` | Exception: Still follow the name `important.log` The document |
| `cache/` | Ignore any level name `cache` The folder and its contents |
| `/config.local.ini` | Just ignore this file in the root directory of the repository |
| `docs/*.tmp` | Just ignore `docs/` Inside the first floor `.tmp`"File |
| `.env` | Ignoring environment variable files is often used to prevent key leakage |

A common pitfall: **Write in the files that have already been tracked by Git `.gitignore` It will not automatically stop tracking**. It needs to be removed from the index first (retaining the disk file):

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git rm --cached File name
git commit -m "chore: Stop tracking mistakenly added files"
```

`git rm --cached ` Only remove from the version management list and do not delete the files on your computer.`git rm file name` Then the disk files will be deleted along with it. There is a big difference between the two.

**Table 4-3 Quick Check Matrix for Regret Medications**

| The things I want to do | Change position | Command | Whether it is recoverable |
|------------|----------|------|------------|
| "Undo just written, not yet.`add`"Alterations | Work area | `git restore file` | no |
| "Revoke"`git add` Retain the content of the file | Temporary storage area | `git restore --staged file` | Yes (The content is still there) |
| Revise the last submitted instruction | Version repository | `git commit --amend -m "New instructions"` | Old commits can be retrieved from reflog |
| Return the historical version and completely discard the subsequent ones | All three districts | `git reset --hard number` | The submitted parts can be retrieved with reflog |
| Undo the old submissions that have been pushed | Version repository | `git revert number` | Yes (and revert back) |
| Find the lost submission number | Reference log | `git reflog` | Not applicable |

 ---

# Article Five: Remote Warehouse and Internet Collaboration

## 5.1 Local and Remote: How to Synchronize two copies

All the previous operations were completed within one's own computer. To back up the project online or hand it over to others, one is needed **Remote warehouse** -- The same Git repository hosted on the website.

```text
Your computer (local warehouse                       The repository on the website (remote repository
┌──────────────────┐   git push Upload  ┌──────────────────┐
│  .git + Work area     │ ──────────────► │  "Far end .git        │
│                  │ ◄────────────── │  Others can also access it   │
└──────────────────┘   git pull Download  └──────────────────┘
```

- `push` (Push): Upload new local commits to the remote location.
- `pull` (Pull): Download the new remote commit to the local machine and merge it.
- `clone` (Cloning): For the first time, completely copy the entire remote repository to your own computer, with all the history included.

**Git itself does not require an Internet connection **; Only `push`, ` pull `, ` clone `, ` fetch` It is these commands that interact remotely that require a network.

## 5.2 Select a hosting platform and build a warehouse

**Table 5-1 Common Code Hosting Platforms**

| "Platform | Website | Features | Suitable |
|------|------|------|------|
| GitHub | github.com | The world's largest open-source community with the most complete ecosystem | Open source projects, international collaboration |
| Gitee (Code Cloud | gitee.com | Fast domestic access with a Chinese interface | When domestic teams and network conditions are limited |
| GitLab | gitlab.com or build your own | It can be privately deployed and has built-in CI/CD | Enterprise Intranet |

 After registering an account, click "New repository" and fill in three items:

1. **Warehouse name** Such as `git_practice` It is recommended to use English letters, numbers and hyphens instead of Spaces.
2. **Public/Private** The public repository is accessible to anyone for viewing and downloading. The private repository is only visible to you and the invitees. All private information must be selected as private.
3. **Do you check "Initialize README /.gitignore/license"?** If it has already been submitted locally, it is recommended **Do not check the box** Otherwise, the remote control will first generate a commit that is not available locally, and the first push is likely to encounter an error message of "unrelated history".

After creation, the web page will display the repository address, in the form of `https://github.com/your-username/git_practice.git` Write it down.

## 5.3 HTTPS and SSH: The Differences between the Two Connection Methods

**Table 5-2 Comparison between HTTPS and SSH**

| "Dimension" | HTTPS | SSH |
|------|-------|-----|
| Address style | `https://github.com/username/repository.git` | `git@github.com: username/repository.git` |
| Identity verification | For each push, enter the username and "Personal Access token" (not the login password). | After configuring the key once, there is no need to enter the password |
| Initial configuration | Zero configuration, copy the address and use immediately | A key pair needs to be generated and the public key pasted on the website |
| Suitable | Just started using, temporary computer | Long-term use on one's own computer |

**Points to note for HTTPS ** Platforms such as GitHub and Gitee no longer accept push notifications with account login passwords. You need to generate a Token in "Settings → Developer Settings → Personal Access Token" on the website, check the repository read and write permissions, and paste it to the password position when pushing. The token is displayed only once and should be properly stored. It must not be written into the code or commit.

**One-time configuration of SSH mode ** (Taking the Windows PowerShell/macOS terminal as an example):

Step 1: Generate the key pair (just press Enter and use the default Settings; if you already have a key, it will ask if you want to overwrite it. Select.`n` And skip generation:

```bash
ssh-keygen -t ed25519 -C "zhangsan@example.com"
```

Generate two files:`~/.ssh/id_ed25519 `(Private key **Never send it to anyone**"And"`~/.ssh/id_ed25519.pub` (The public key can be posted on the website.)

 Step 2: Copy the public key content to the clipboard

```bash
# Choose any one of the systems to execute. Do not type both at once
# Windows PowerShell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
# macOS
pbcopy < ~/.ssh/id_ed25519.pub
```

Step 3: Paste and save in "Settings → SSH and GPG keys → New SSH Key" on the website. Write the name of this computer as the title, for example `Alice-Windows`.

 Step 4, test the connection

```bash
ssh -T git@github.com
```

"See `Hi username! You've successfully authenticated` That is, successfully (Gitee changed the domain name to.`git@gitee.com`).

## 5.4 Associate the remote repository

 Execute within the local repository directory:

```bash
# Enter line by line in sequence. Press Enter after each line is typed
cd ~/git_practice
git remote add origin https://github.com/Your username/git_practice.git
git remote -v
```

`origin ` It is the default alias of the remote repository, not a fixed technical term, but just a convention.`git remote -v ` List the associated remote addresses and their purposes`fetch `"Pull"` push` For push notifications. If the address is written incorrectly:

```bash
git remote set-url origin The correct address
```

## 5.5 First Push

```bash
git push -u origin main
```

Meaning: To refer to the local `main` The commit of the branch is pushed to the name `origin` A remote repository;`-u ` Establish an "upstream tracking relationship", and only tap on this branch in the future`git push ` Ok. There's no need to write any more`origin main`.

If it was generated when the website created the repository `README.md` However, if it is not available locally, the push will be rejected and a prompt will be given `Updates were rejected because the remote contains work that you do not have locally`. Two treatments:

- The remote submission is just an automatically generated README: First `git pull --rebase origin main` Connect the remote submission to the local front, and then `git push`.
- The contents on both sides are completely unrelated and the remote content is confirmed to be invalid: it can only be used on your own exclusive repository `git push --force-with-lease`""`--force` Security will be checked to see if there are any new submissions from others remotely. **When multiple people are collaborating, don't force them** It will erase others' submissions.

## 5.6 Retrieve Remote Updates:`git fetch ` with`git pull`

**Table 5-3 Quick Reference to Remote Synchronization Commands**

| Command | "Action" | Whether to modify the workspace files |
|------|------|--------------------|
| `git fetch` | Only download the latest remote record to the local device without modifying the current file | no |
| `git pull` | Download and merge with the current branch, which is equivalent `fetch` + ` merge` | is |
| `git pull --rebase` | After downloading, "connect" the local submission after the remote submission to make the history more linear | is |
| `git push` | Upload and submit locally | no |

Suggested sequence: Before starting work each time `git pull` Done `git add`, ` git commit `Later` git push `. If there are any unsubmitted changes locally,` git pull `A coverage conflict may be prompted. Submit first or save temporarily (see Article 7)` git stash` Pull again.

## 5.7 Clone someone else's repository from scratch

```bash
# Enter line by line in sequence. Press Enter after each line is typed
cd ~
git clone https://github.com/User name/Warehouse name.git
cd Warehouse name
git log --oneline
```

`git clone ` It will automatically create a folder with the same name and complete the process`git init `"Associated` origin `And download all the history and files without having to do it manually first` git init `. You can clone the key by changing the address to SSH format, for example` git clone git@github.com: username/repository name.git`.

Only clone the most recent few submissions to save time:`git clone --depth 1 address` What is obtained is a shallow repository, lacking a complete history. It is suitable to only look at the latest code.

## 5.8 Switch to another computer and continue working

1. Run on the original computer `git push` Confirm `git status` Clean.
2. Install Git and configure it on the new computer `user.name` with `user.email` Prepare the HTTPS token or SSH key.
3. "Execution"`git clone repository address ` Enter the directory and continue editing.`git add `, ` git commit `, ` git push`.
4. Before returning to the original computer to continue working `git pull` Retrieve the changes pushed by the new computer.

## 5.9 Create your own project and invite others to join

After building your own warehouse, there are two ways to involve others: **Invite directly as a collaborator ** Or **Open Fork for the other party to submit PR**. Which one to choose depends on whether the other party is a team of acquaintances or an unspecified public.

### 5.9.1 Path A: Invite collaborators to enter the same repository

Suitable for small teams, private projects, and internal network collaboration within companies. After the other party was added, the operation was **This is your warehouse** No need to create a separate copy.

 Build the database and push the first version content (on your own computer, type each step one by one, and then proceed to the next step after each step is completed):

 Step 1: Enter the project folder and initialize the repository

```bash
cd ~/md-guides
```

```bash
git init -b main
```

 Step 2: Add all files to the temporary storage area and submit:

```bash
git add .
```

```bash
git commit -m "docs: Initialize the project"
```

 Step 3: First, create an empty warehouse on the web page, then associate it with the remote address and push it

```bash
git remote add origin https://github.com/Your username/md-guides.git
```

```bash
git push -u origin main
```

 Invite the other party on the web page (take GitHub as an example):

1. Open your own warehouse →`Settings ` → ` Collaborators ` → ` Add people`.
2. Enter the other party's username or registered email address, select the permission level, and send the invitation.
3. After the other party clicks "Accept invitation" in the account notification or email to accept it, that's it `git clone` And push it.

The corresponding entry for Gitee is "Management → Warehouse Member Management → Add Member". GitLab is `Project → Members → Invite members`.

**Table 5-4 Common Permission Levels**

| Gear position | What can be done | Suitable |
|------|----------|------|
| Read (Read-only | View, clone, download, but not push | Only for review by reviewers and stakeholders |
| "Write (writable) | Pull, push branches, create and merge PRS | The actual developer is most often awarded |
| Admin (Administrator | It includes write permission, and also allows you to manage members, modify repository Settings, and delete repositories | Project leader, grant with caution |

Even if the Write permission is granted, it is still recommended to grant it `main` Add protection rules to prevent anyone from directly pushing unreviewed content to the main trunk: repository `Settings → Branches → Add branch protection rule` Fill in the branch name `main` Check "Require a pull request before merging". In this way, everyone (including yourself) can only join the main body through PR, and history will be more controllable.

### 5.9.2 Path B: Public repository, waiting for others to Fork and then submit PR

Suitable for open-source projects, tutorial collections, and scenarios where strangers are also expected to contribute. **There's no need to know who the other party is, nor is it necessary to send out invitations one by one**.

 Four things a creator needs to prepare

1. The warehouse is set as `Public` Write it well `README.md` Describe the project's purpose, directory structure and local operation mode.
2. write `.gitignore` Explicitly exclude temporary files and configurations containing keys.
3. "Add `LICENSE` (Such as MIT, Apache-2.0), specify how others can use and redistribute.
4. Optional: Write `CONTRIBUTING.md` Explain how to open a branch, how to submit a PR, the format for submitting information and test commands.

After the other party sends the PR, the creator is on the web page `Pull requests` Open it: View `Files changed` Line-by-line differences, leave messages on corresponding lines, and request supplementary modifications; If the other party continues to submit and push in the same branch, the PR will be updated automatically. Click after confirming that there are no errors `Merge pull request` Merge and then delete the merged remote function branches. If the changes are not appropriate, click `Close pull request` Just close it. It won't contaminate the warehouse.

## 5.10 How can I join someone else's project

 Corresponding to the above two paths, there are also three scenarios for joining someone else's project.

### 5.10.1 Scenario A: Receiving an invitation from a collaborator and directly participating in the same warehouse

Prerequisite: The other party has added you as a Write collaborator in the repository Settings, and you have accepted the invitation. Follow the steps below **Implement item by item** After each step, press Enter and wait for the command to end before proceeding to the next step.

 Step 1: Download the other party's repository to your own computer and enter the folder just generated:

```bash
git clone https://github.com/The username of the other party/Project Name.git
```

```bash
cd Project Name
```

Step 2, from the present `main` Create your own functional branch (do not directly in `main` (Revised above)

```bash
git switch -c feature-My changes
```

Step 3 **Stop** Modify the files in the project with the editor, save them and return to the terminal. Put the changes in the temporary storage area:

```bash
git add .
```

 Step 4: Save the content of the temporary storage area as a single submission

```bash
git commit -m "feat: Explain this change"
```

Step 5: Push this branch to the other party's warehouse.`-u ` Remember the upstream. From now on, this branch only needs to be`git push`):

```bash
git push -u origin feature-My changes
```

Step 6: If the repository has enabled branch protection, then initiate a PR for this repository on the web page and wait for the project leader to merge it. If direct push is allowed and what you have changed is exactly `main` Execute first `git pull --rebase` Synchronize others' submissions and then execute `git push origin main` These two points should also be typed in two separate times and cannot be combined on the same line.

### 5.10.2 Scenario B: Participating in a public project through Fork without an invitation

This is the most common way to participate in open source projects. What you have is one **One's own copy (fork** Apply to merge the changes into the original project through PR.

Step 1: Open the other party's repository on the web page and click on the top right corner `Fork` Select your own account and generate it `Your username/project name`.

Step 2, cloning **The address forked by oneself** Go to the local area (execute the three commands line by line in sequence, press Enter for each one to end):

```bash
# Enter line by line in sequence. Press Enter after each line is typed
cd ~
git clone https://github.com/Your username/Project Name.git
cd Project Name
```

 Step 3: Add the original project as an upstream remote (only add once; check with the second one after the first one is executed)

```bash
git remote add upstream https://github.com/Original author/Project Name.git
```

```bash
git remote -v
```

**Table 5-5 Two remote Aliases in the Fork scenario**

| Alias | "Pointing to | Purpose |
|------|------|------|
| `origin` | The fork under your own account | Push your own branch and the source of initiating PR |
| `upstream` | The original author's warehouse | It is only used to obtain the latest progress from the upstream and usually has no write permission |

 Step 4: Open a branch to make changes and push them to your own fork. Execute step by step:

 ① Create and switch to the function branch:

```bash
git switch -c feature-My changes
```

② **Stop** Modify the file and save it. Return to the terminal to temporarily store the changes:

```bash
git add .
```

 ③ Save the changes as one and submit:

```bash
git commit -m "fix: Fix a certain problem"
```

 ④ Push this branch to your own fork:

```bash
git push -u origin feature-My changes
```

Step 5, initiate a PR on the web page: Open the page you forked and click `Contribute → Open pull request`; Or open the original warehouse ` Pull requests → New pull request → Compare across forks`, **Select the source from the function branch forked by yourself and the target from the original repository ` main`**. Fill in what has been changed and why, and submit it for review.

 Step 6: Synchronize the upstream update (to prevent the PR from being mixed into irrelevant commits due to fork lag), and execute it step by step in two phases:

Stage One: Put your own `main` Updated to the latest upstream

```bash
git fetch upstream
```

```bash
git switch main
```

```bash
git merge upstream/main
```

```bash
git push origin main
```

Phase Two: Connect your own functional branches to the updated ones `main` Above

```bash
git switch feature-My changes
```

```bash
git rebase main
```

If this step reports a conflict, **Stop** Execute after removing conflict markers and selecting content as per Section 6.4 `git add` Execute again `git rebase --continue`; The base-changing process is no longer necessary ` git commit`. Execute the last one only after the conflict has been resolved

```bash
git push --force-with-lease origin feature-My changes
```

`--force-with-lease ` Only for **Your own exclusive functional branch ** Used to update the history of the pushed branches; It will refuse to overwrite when someone else submits remotely, for example`--force` Safety. **Never use forced push on the public backbone.**

### 5.10.3 Scenario C: Only wanting to download or view, not participating in modification

Use it directly `git clone repository address` Get the full history or click on the webpage `Code → Download ZIP` Download the compressed package. Read-only use does not require a GitHub account, nor does it need fork or PR.

### 5.10.4 Six Common Pitfalls When Joining Someone else's Project

1. **The wrong address was cloned** The Fork process should clone the one under your own account `origin` Rather than the original warehouse `upstream` ; The latter usually does not have write permission and cannot be pushed up.
2. **The target branch of PR has been wrongly selected ** The target is the original warehouse `main` The source is the functional branch forked by oneself.
3. **"Directly here `main` Upgrade and raise the PR** First `git switch-c function branch name` One PR only addresses one issue, making review and rollback clearer.
4. **fork has not been updated for a long time ** Before submitting a PR, first synchronize the upstream according to step 6 of 5.10.2; otherwise, a large number of historical submissions from others will be included in the PR differences.
5. **Accidentally brought the key, password, and large file into the PR** The PR content of the public project is visible to all and used before submission `git status` with `git diff --staged` Check item by item.
6. **Treat "Fork" as "automatic synchronization"** Fork merely creates a copy. After that, new commits from the upstream will not automatically enter your fork and must be done manually `git fetch upstream` Merge again.

## 5.11 How to choose between the two collaboration entry points

**Table 5-6 Comparison of Inviting Collaborators with Fork plus PR**

| "Dimension" | Invite collaborators (in the same warehouse) | After forking, extract PR (two repositories) |
|------|------------------------|--------------------------|
| Whether the other party needs to be invited | If necessary, the project leader should add them one by one | No need. Anyone can participate in the public warehouse |
| The cloned address of the other party | Original project address | The address forked by the other party themselves |
| Push permission | With Write permission, branches can be pushed directly | You can only push your own fork and cannot directly push the original repository |
| Modify to enter the main trunk | Directly push or raise PR and then merge | The merge must be reviewed by the maintainer through PR |
| How to reclaim permissions | The project leader removed the collaborators | Turn off PR; Do not grant write permission to the original repository |
| Typical scenarios | Company teams, course groups, private projects | Open source projects, tutorial collections, public contributions |

 The selection criteria for zero-basis scenarios: When working on a project with acquaintances or a fixed group, the most direct approach is to use "inviting collaborators + backbone protection + functional branches". The project should be made public for strangers to improve together. Using "public repository + Fork + PR" is safer and there is no need to give the write permission of the repository to strangers.

**Table 5-7 Comparison of Entry Names for the Three Platforms**

| "Action" | GitHub | Gitee | GitLab |
|------|--------|-------|--------|
| Invite collaborators | Settings → Collaborators | Management → Warehouse Member Management | Members |
| Replica warehouse | Fork | Fork | Fork |
| File a merger application | Pull Request (PR) | Pull Request/Merge request | Merge Request (MR) |
| Upstream synchronization | `upstream`"Remote" | `upstream`"Remote" | `upstream`"Remote" |

 ---

# Part Six: Branching and Merging

## 6.1 What is a branch

A submission history is like a timeline; **Branch** A (branch) is another timeline that branches out from a certain submission point. The two lines move forward independently without interfering with each other and will converge when necessary.

```text
                 ┌── Function branch feature-login ── C4 ── C5 ──┐
C1 ── C2 ── C3 ──┴────────── Main trunk main ────────── C6 ─────┴── Merge submission C7
```

Typical use: Main trunk `main` Always remain deliverable; When adding new features or fixing bugs, from `main` Open a branch, try it randomly, submit it randomly, and then merge it back after confirming that there are no errors `main`. Even if it goes wrong, just delete this branch and the main trunk will remain unscathed.

 A branch is not a copy of an entire folder but a "tag pointing to a certain commit". Its creation and switching are almost instantaneous and take up very little space.

## 6.2 View, Create and switch branches

```bash
# Choose any one of the purposes to execute. Do not type all four at once
git branch              # List the local branches, with an asterisk indicating the current branch
git branch feature-a    # Create a new branch from the current commit
git switch feature-a    # Switch to this branch (New version recommended)
git switch -c feature-b # Create and switch to a new branch immediately
```

Old writing style `git checkout feature-a` with `git switch feature-a` Equivalent;`git checkout -b feature-b ` with`git switch -c feature-b` Equivalent. When switching branches, Git will rewrite the workspace files to the form of the last commit of the target branch. Therefore **The current changes should be submitted or temporarily saved before switching** Otherwise, it will be rejected or taken over, causing chaos.

To view all branches (including remote ones):`git branch -a `; ` origin/main `Indicates the remote end during the last synchronization with the remote` main` The location.

## 6.3 Work on the branch and merge back into the main branch

 A complete example, executed step by step:

 Step 1: Create and switch to the function branch

```bash
git switch -c feature-a
```

Step 2 **Stop** Modify with the editor `note.txt` Add a new piece of content and save it, then return to the terminal for temporary storage and submit

```bash
git add note.txt
```

```bash
git commit -m "feat: Add new paragraphs to the branch"
```

 Step 3: Cut back to the main trunk and merge (tap two in sequence):

```bash
git switch main
```

```bash
git merge feature-a
```

`git merge feature-a ` The meaning is "ba.`feature-a ` Merge the changes on it into the current branch.`main` " If two branches are modified to different files or different lines of the same file, Git usually automatically generates a "merge commit" without the need for human intervention.

 There are two merger strategies:

- **fast-forward Merge**: `main ` There are no new commits after the fork. Just put it`main ` The pointer moves directly to`feature-a` The latest submission does not generate additional merge submissions. History is a straight line.
- **three-way merge** When each of the two branches has a new commit, Git merges them based on the common ancestor to generate a new merge commit.

If you want to retain the record of "A merge was done here" even when fast-forwarding:`git merge --no-ff feature-a`.

## 6.4 Conflict: Why Did the car crash occur and How to Solve It Step by Step

**Conflict **(conflict) occurred when two branches were modified ** The same content** Git cannot decide for you which version to keep. This is not a mistake; rather, it requires people to make a choice.

 The minimum steps to reproduce a conflict (you can try it in the practice directory. At each step, stop to modify the file and then type the next command):

Step 1: Cut to `main` :

```bash
git switch main
```

Step 2, handle `note.txt` Change the first line to "Main version" and save it, then temporarily save and submit:

```bash
git add note.txt
```

```bash
git commit -m "docs: Modify the first line of the main structure"
```

Step 3: Cut `feature-a` :

```bash
git switch feature-a
```

Step 4, handle `note.txt` Change the first line to "Branch version" and save it, then temporarily save and submit:

```bash
git add note.txt
```

```bash
git commit -m "docs: Modify the first line of the branch"
```

Step 5: Cut back `main` And attempt to merge, triggering a conflict:

```bash
git switch main
```

```bash
git merge feature-a
```

"Git output `CONFLICT (content): Merge conflict in note.txt`, ` git status `"Display` Unmerged paths `. Open` note.txt` You will see conflict markers

```text
<<<<<<< HEAD
Main version
=======
Branch version
>>>>>>> feature-a
```

**Table 6-1 The Meanings of Conflict Markers**

| Mark | Meaning |
|------|------|
| `<<<<<<< HEAD` | The current branch (here referring to.`main` The content starts here |
| `=======` | The dividing line between the two contents |
| `>>>>>>> feature-a` | The content of the merged branches ends here |

 Solution steps

1. Replace the entire conflict block with the editor **The final desired text** And delete `<<<<<<<`, `=======`, `>>>>>>>` Three lines of marking. For example, it can be directly written as "The final version after the merger of the two editions".
2. Save the file.
3. Tell Git that the conflict has been resolved (two steps are executed in sequence and in installments)

```bash
git add note.txt
```

```bash
git commit -m "merge: Merge feature-a And resolve the conflict in the first line"
```

4. with `git status` Make sure it's clean and use it `git diff main..feature-a` Or open the file content to review the result.

If you want to return to the state before the merge halfway through the change:`git merge --abort` (Only available when the merge has not yet been submitted). If there are many conflicts and it's hard to take action, you can open the source Code management panel of VS Code. It provides "Accept Current/Accept incoming/Retain Both" buttons for block selection.

## 6.5 Delete and Clean up branches

```bash
# Choose any one of the purposes to execute. Do not type all three at once
git branch -d feature-a     # Delete the merged branches (safe, unmerged ones will be rejected)
git branch -D feature-a     # Forced deletion, even if not merged yet, is at your own risk
git push origin --delete feature-a  # Delete the remote branch
```

After the merge is completed, deleting the temporary function branch can keep the branch list clean and tidy. A branch is merely a label. Deleting a branch will not delete the committed content that has already been merged into the main trunk. However, if an unmerged commit only exists in this branch, after forced deletion, it can only rely on `reflog` Try to retrieve it.

## 6.6 Pull Requests and Merge Requests (PR/MR)

In team or open-source collaboration, it is usually not directly directed towards the main trunk `push` Instead, follow the review process on the website:

1. "Take the warehouse `fork` Copy it to your own account or open a function branch in the original repository.
2. Modify, submit and push on your own branch.
3. Launch on the website **Pull Request (GitHub, abbreviated as PR ** or **Merge Request (GitLab/Gitee, abbreviated as MR ** Select "From My Function Branch → Merge into the Other Party's main branch".
4. The web page displays line-by-line differences, and others comment, review, and request modifications. Continue submitting on the branch, and the PR will be updated automatically.
5. After the review is passed, the maintainer clicks "Merge" to complete the merge, and then the remote function branch can be deleted.

 The advantages of this process are: changes are reviewed before entering the main trunk, discussions are documented, and automatic checks (tests, format verification) can be run before merging.

## 6.7 Common Branch Conventions

| Branch name | "Role" | Explanation |
|--------|------|------|
| `main` | Stable main trunk | It is always in a runnable and publishable state and does not develop directly here |
| `feature/xxx` | Function branch | from `main` Send it out and merge it back after completion `main` |
| `fix/xxx` | "Fix branch | Specialize in fixing a certain problem |
| `release/x.y` | Publish branch | Temporary frozen branches when preparing for version release |

For personal projects, only `main` Just add a few functional branches; there's no need to copy complex models directly. The larger the team size, the more necessary it is to unify the naming and merging rules.

 ---

# Article 7: How to Use It Every Day

## 7.1 Fixed cycle of personal projects

 There's no need to memorize dozens of commands. For personal use, just repeat these five steps, type each one step by step, and don't paste the entire block

 Step 1: First, check the current status:

```bash
git status
```

Step 2 **Stop** Modify the file and save it. Then go back to the terminal and execute steps 3 to 5 (press Enter after each item is typed, and type the next one after it is completed):

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git add .
git commit -m "feat: Explain what has been changed this time"
git push
```

Add the one before the conclusion `git status` Make sure the work area is clean. Form the habit of "submitting one small step at a time" : Submit once every descriptive change is completed. This is more convenient for going back and easier to write a clear explanation than accumulating a whole day of revisions.

## 7.2 Fixed cycle of team projects

 Carry out step by step in stages. Operations on the web page in the middle need to be stopped and completed:

 Phase One: Synchronize the main trunk and open the functional branches in parallel (three in sequence):

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git switch main
git pull
git switch -c feature-xxx
```

Phase Two **Stop** Modify the file, test and save, and then submit and push the functional branches in sequence:

```bash
git add .
```

```bash
git commit -m "feat: xxx"
```

```bash
git push -u origin feature-xxx
```

Phase Three **Stop** Initiate a PR/MR On the web page, wait for review and merge. After the merge is completed, return to the local area for cleaning

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git switch main
git pull
git branch -d feature-xxx
```

Two disciplines can avoid the vast majority of troubles: **Pull before you start **, ** Not here `main` It can be directly modified and pushed online** (Unless explicitly permitted by the team).

## 7.3 Self-check Checklist before submission

1. `git status` Are all the listed documents the ones I want to submit this time? Have you brought in the temporary files, screenshots, and password-protected configurations?
2. `git diff --staged` Are the additions and deletions in it in line with expectations? Was there any accidental deletion of lines or debugging of code?
3. Can the submission instructions enable those who are unaware to understand the purpose of the changes?
4. Is there anything that should be added `.gitignore` But a document that keeps recurring?
5. In team projects, is local lagging behind remote?`git pull` Has it been executed?

## 7.4 Comparison of Graphical interface Tools with Command Lines

The command line is not the only entry point. The graphical interface turns the same actions into buttons, which is suitable for those who don't want to remember commands. Both operate on the same document `.git` History can be used interchangeably.

**Table 7-1 Common Graphical Interface Tools**

| Tools | "Platform | Features | Suitable |
|------|------|------|------|
| GitHub Desktop | Windows / macOS | The interface is extremely simple, with good support for Chinese, and it works smoothly with GitHub/Gitee | A complete beginner's guide with no prior knowledge |
| VS Code Source Code Management | Windows / macOS / Linux | When writing documents or code, the sidebar directly submits, views differences, and resolves conflicts | People who have already edited files with VS Code |
| TortoiseGit | Windows | Integrate into File Explorer, right-click menu operation | People who are accustomed to the right-click menu in Windows |
| Sourcetree | Windows / macOS | Branch diagrams are intuitive and have relatively comprehensive functions | People who need to clearly understand the history of complex branches |

**Table 7-2 Comparison of command lines and interfaces for the same action**

| "Action" | Command | Operations in GitHub Desktop/VS Code |
|------|------|-----------------------------------|
| View changes | `git status `, ` git diff` | On the "Change" list on the left, click on the file name to see the difference between red and green |
| Put it in the temporary storage area | `git add file` | Click the one next to the file name `+`(VS Code) or check File (Desktop) |
| Submit | `git commit -m "..."` | Fill in the instructions box and click "Submit" or "Commit". |
| Push | `git push` | Click "Push/Push" or the Sync arrow |
| "Pull" | `git pull` | Click "Pull" or the sync arrow |
| Build a branch | `git switch-c name` | Click on the branch name at the bottom and select "New Branch". |
| Resolve conflicts | After amending the document `git add` + ` git commit` | In the conflict panel, click "Accept Current/Accept Incoming" to mark the issue as resolved |

Recommended route: First, use GitHub Desktop or VS Code to create an intuitive experience of "commit - Push". When encountering errors, switch to the command line to check `git status` When compared with the complete error-reporting text, understanding will be much faster.

## 7.5 Common Supplementary Commands

**Table 7-3 Quick Reference of Supplementary Commands**

| Command | Purpose | Attention |
|------|------|------|
| `git stash` | Temporarily put away the current unsubmitted changes, and the workspace will become clean | Used for temporarily cutting branches and pulling remote ones first; After `git stash pop` Retrieve |
| `git stash list` | View the list of temporarily stored stash | It can be stashed multiple times and retrieved by number `git stash pop stash@{1}` |
| `git tag v1.0` | Attach a version label to the current submission | It is often used for publishing nodes; Push tags for `git push origin v1.0` |
| `git show number` | Check which lines were changed in a certain submission | The number is available.`git log --oneline` check |
| `git cherry-pick number` | Move one of the commits from another branch over separately | Just move this one and do not merge the entire branch |
| `git clean -n` | Preview which untracked files will be deleted | add `-f` It was truly deleted. **Irrecoverable** Be sure to check the preview before execution |
| `git shortlog -sn` | Count the number of submissions by author | View contribution distribution |
| `git blame file` | Display line by line who submitted the modification at the end of each line and in which time | Locate the origin of a certain sentence or line of code |

`git stash ` This is the most worthwhile supplementary command for beginners to master: When you are asked to handle other matters first while making changes,`git stash ` Collapse changes → Branch cutting processing completed → Back`git stash pop ` Continuing is much cleaner than forcibly submitting a "temporary change". Before retrieving, make sure the work area is clean. Otherwise, if the same content is modified on both sides, it will be lost`pop ` Report conflict; At this point, the conflict steps in Article 6 are followed. The stash entry will remain in the list until the conflict is resolved. Default`git stash ` It is used when new files that have not been tracked need to be folded together`git stash -u`.

 ---

# Article 8 Error Reporting and Accident Handling

## 8.1 Understand the three-step method of error reporting

 When the terminal shows red or a large section of English, follow these three steps to read:

1. **Read the last three lines first.** Git often places the most crucial reasons or suggestions at the end, for example `hint:` The prompt at the beginning often directly provides available commands.
2. **Recognize the first key word.** Such as `not a git repository`, ` Permission denied `, ` rejected `, ` conflict `, ` pathspec` Match directly in the matrix of 8.2.
3. **Back to `git status`.** It indicates that the current state is normal, in the process of merging, in the process of changing bases, or the conflict has not been resolved. Avoid randomly trying commands based on intuition.

Please attach the full text of the error report `git status` The output is copied and saved together, which is much more efficient when seeking help. Don't just cut the last line.

## 8.2 Common Error Diagnosis Matrix

**Table 8-1 Common Errors and Their Handling**

| Error message keywords | The fundamental cause | Handling method |
|------------|----------|----------|
| `not a git repository` | The current directory is not a repository or does not exist `.git` | First,`cd ` Enter the correct folder; Or execute in this directory`git init` |
| `fatal: could not read Username ` / ` Authentication failed` | The HTTPS identity credentials are missing or the token has expired | Replace passwords with personal access tokens; Or change the SSH key; "Check `git remote -v` Is the address spelled wrongly |
| `Permission denied (publickey)` | The SSH public key has not been added to the website, or the private key path is incorrect | Redo the public key upload of 5.3;`ssh -T git@github.com` Verification |
| `Could not resolve host ` / ` Failed to connect` | The network is disconnected, the agent is not assigned, or the website address is written incorrectly | Check the website and the network; The company network requires an agent:`git config --global http.proxy http://address:port` |
| `failed to push some refs ` / ` Updates were rejected` | Remote submissions are available but not locally | First,`git pull --rebase ` After resolving any possible conflicts`git push` |
| `refusing to merge unrelated histories` | Both local and remote have been independently initialized | Use it after confirming the content selection `git pull --allow-unrelated-histories origin main` |
| `Your local changes to the following files would be overwritten by merge` | There are unsubmitted changes locally.`pull` It will cover | First,`git add ` + ` git commit `Or` git stash `Put away, then` git pull` |
| `CONFLICT (content)` | The two branches were changed to the same place | Delete conflict tags, select content as per 6.4 `git add` Submit later |
| `pathspec 'xxx' did not match any files` | The file name is written incorrectly, does not match the case, or is not in the current directory | `git status` Copy the exact file name; Note the difference in case between Windows and Linux |
| `nothing to commit, working tree clean` | There are no changes to submit (not an error report) | Confirm that the file has been saved and the changes are in compliance `.gitignore` Rules |
| `LF will be replaced by CRLF` | The line breaks in Windows and Unix are different (warning, not error) | Configure according to 2.4 `core.autocrlf input`; When prompted, it can be ignored or executed ` git add --renormalize.` |
| `detached HEAD` | The HEAD directly points to a certain commit and is not on any branch | Just check if the old version works properly. It should continue to be developed `git switch -c New branch name` Connect the branch |
| `error: failed to push... (fetch first)` | The same as "New submissions remotely" | As above, pull first and then push |
| `fatal: unable to access... SSL certificate problem` | System certificate or proxy interception issues | Proofread the company's agency certificate; Configure the certificate only in a confirmed secure environment following the instructions of the network administrator. Do not directly disable SSL verification globally |

## 8.3 First Aid Steps for four common types of Accidents

**Incident One: The file was deleted or modified and has not been submitted yet**

 First, confirm the status with the first one, and then restore it with the second one (in two installments):

```bash
git status
```

```bash
git restore File name
```

As long as the file existed in the last submission, it can be restored to the state of the last submission. If already `git add` After the deletion action, first `git restore --staged file name` again `git restore file name`.

**Incident Two: The changes were submitted to the wrong branch**

 The changes are still local and have not been pushed yet. Follow the four steps in sequence (press Enter after each step to confirm success and then type the next one):

 Step 1: Switch to the correct branch

```bash
git switch Correct branch
```

 Step 2: Extract the wrongly submitted changes:

```bash
git cherry-pick Incorrect submission number
```

 Step 3: Switch back to the wrong branch

```bash
git switch Incorrect branch
```

Step 4: Delete the false commit on the erroneous branch (run first)`git log --oneline` (Verification number)

```bash
git reset --hard HEAD~1
```

`HEAD~1 ` Indicates "The previous commit of the current submission". Confirm first`git log --oneline ` Execute only when the number is correct`reset --hard`.

**Incident 3: Submitting the password, token or ID number**

**The processing sequence cannot be reversed** :

1. Go to the corresponding platform immediately **Revocation, reset** Leaked keys or tokens. As long as you have been pushed to a public repository, you should assume that it has been scanned by an automated program. Changing the password is the first step.
2. Then completely clear this file from the history (if used)`git-filter-repo` Instead of just deleting the current file, the old content is still retained in the historical submission.
3. After cleaning, forcefully push and notify the collaborators to re-clone. Private warehouses also need to clear their history; it's not enough to simply "change to private" them.

**Incident Four: Mistakenly submitted large files (videos, compressed packages, installation packages)**

When not pushed `git reset --soft HEAD~1` Withdraw the submission, remove the large file from the directory and write it in `.gitignore` Resubmit. If it has been pushed, the history needs to be cleared (the same as step 2 of Incident 3), and the large files should be moved to a dedicated storage location at the same time. Git repositories are not suitable for storing large-sized binary files that change frequently.

## 8.4 How to explain the problem clearly when seeking help

 Paste the output of the following four commands to the assistant (execute them one by one and copy the output one by one), and most problems can be located in one round:

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git --version
git status
git remote -v
git log --oneline -5
```

Plus: You carried it out **Complete command **(Including quotation marks and parameters) ** Complete error message **(Don't just cut one line.) ** What do you expect to happen **, ** What actually happened**. Avoid continuous attempts before figuring out the reason `--force`, ` reset --hard `, ` clean -fd` Such destructive commands.

 ---

# Appendix A Terminology, Misconceptions and Exercises

## A.1 Terminology Comparison

**Table A-1 High-frequency Terms for Beginners**

| English | Chinese | A plain explanation |
|------|------|------------|
| repository / repo | Warehouse | The entire folder managed by Git includes `.git` History |
| `.git` | "Git directory" | The historical archive hidden in the folder will no longer be a warehouse if deleted |
| commit | Submit | One formal archiving, with a number, author, and description |
| hash / SHA | Submission Number | A unique string of numbers submitted can be identified by the first 7 digits |
| working tree | Work area | You are editing a file that is visible to the naked eye |
| staging area / index | Temporary storage area | The list to be archived before submission |
| untracked | Not tracked | New file. I haven't seen Git yet |
| HEAD | Current position | A pointer pointing to "the branch or commit you are currently in" |
| branch | Branch | A parallel timeline branched off from a certain submission |
| main / master | Default trunk | The first branch when building a new warehouse is now widely used `main` |
| merge | Merge | Merge the changes of one branch into another |
| conflict | Conflict | Two changes collide on the same line and require someone to make a choice |
| remote | "Remote" | Another repository hosted on the website |
| origin | Remote alias | The default name given to the first remote repository |
| push / pull | Push/Pull | Upload for local submission/download for remote submission |
| clone | Cloning | It was the first time to fully copy the remote repository to the local machine |
| fork | Reproduction | Copy someone else's repository on the website to your own account |
| PR / MR | Pull request/Merge request | Initiate "Please review and merge my changes" on the webpage. |
| stash | Temporary storage modification | Temporarily put away the unsubmitted changes and retrieve them later |
| `.gitignore` | Ignore the rule file | Specify which files are not included in Git management |
| reflog | Reference log | Record the movement trajectory of the HEAD to retrieve lost commits |

## A.2 Common Misunderstandings for Beginners

1. **Thought `git add` It's just saved.** `add ` Just put it on the to-do list. It must be done again`commit ` Only then was it truly written into history; Before turning off the computer`git status` If it still shows "Pending submission", it means it hasn't been archived yet.
2. **Directly in the original data folder `git init`.** You should first use a dedicated practice directory. Especially, do not try the command in the installation directory, system folder or folder where important photos are stored.
3. **the `git reset --hard` When "undo" is used casually.** It will discard unsubmitted changes; Only return the submitted options `--soft`/`--mixed ` Before changing history, take a look first`git status`.
4. **Set global ignore or repeat for a single file `add` Large file.** Temporary documents should be included `.gitignore`; Files that are already being tracked should be filed first ` git rm --cached`.
5. **Thinking that the push failed, they kept adding `--force`.** Push notifications are usually rejected because there is a new submission remotely first ` git pull` ; Forced promotion may overshadow others' labor achievements.
6. **Write the password and token into the configuration file and then submit.** The key is only stored on the local machine `~/.ssh` Or use environment variables. Once committed, it must be immediately revoked, reset and the history cleared.
7. **Write the document that needs to be compared line by line in Word.** Word documents can only be replaced as a whole in Git. Use it when there is a need for line-by-line differences `.md` or `.txt`.
8. **After mixing the English case and lowercase file names, transfer the project across platforms.** Windows does not distinguish between upper and lower case by default, while Linux does. It can be created in the same directory `Note.txt` with `note.txt` There will be problems when collaborating.
9. **Without following the prompts, I kept pressing the Enter and couldn't find the submission note editor afterwards.** `git commit ` Forget to add`-m ` It will open the editor; Every time I submit during the beginner stage, I bring it along`-m "Explanation"` That's it.
10. **Thinking that "pushing it online" is equivalent to "automatically backing up unsubmitted changes".** `push ` Only upload the submitted records; no`add `"None"` commit` The content will not be uploaded.

## A.3 30-minute hands-on practice

 The following script goes through the entire process of "initialization → commit → file modification → branch → conflict → resolution → recall and retrieve" in an independent temporary directory. The entire process does not require an Internet connection, does not touch the system directory, and does not change your global Git configuration. It is suitable to run it once first and then manually type it.

Windows user opens **Git Bash **(Start Menu search `Git Bash` For macOS/Linux users, open the terminal, copy and paste the entire paragraph and press Enter:

```bash
set -e
DIR="$HOME/git_practice_run"
if [ -e "$DIR" ]; then
  echo "The practice catalogue already exists:$DIRPlease change the directory name before running. (This script will not delete existing files.)"
  exit 1
fi
mkdir -p "$DIR"
cd "$DIR"

git init -q -b main
git config user.name "Practice User"
git config user.email "practice@example.com"

printf 'The first line: Practice begins.\n' > note.txt
git add note.txt
git commit -q -m "feat: Newly built note.txt"

git switch -q -c feature-a
printf 'The first line: Practice begins.\nThe second line: Branch rewriting.\n' > note.txt
git add note.txt
git commit -q -m "docs: Rewrite the second line of the branch"

git switch -q main
printf 'The first line: Practice begins.\nThe second line: New main trunk added.\n' > note.txt
git add note.txt
git commit -q -m "docs: Add a second row to the main trunk"

set +e
git merge feature-a >/dev/null 2>&1
set -e
grep -q '<<<<<<<' note.txt && echo "The conflict has been triggered as expected"

printf 'The first line: Practice begins.\nThe second line: The final version after the merge.\n' > note.txt
git add note.txt
git commit -q -m "merge: Merge feature-a And resolve conflicts"

git restore note.txt
printf 'Temporary changes, ready to be revoked\n' >> note.txt
git restore note.txt
echo "The workspace restoration has been completed."

echo "=== Ultimate history ==="
git log --oneline --graph
echo "=== Final file content ==="
cat note.txt
```

Expected to see `The conflict has been triggered as expected` A commit graph with forks and merges, and two lines of final text. The script is only available `$HOME/git_practice_run` When it does not exist, create a new one. If it already exists, exit directly without deleting or overwriting any existing files. When practicing repeatedly, rename the old directory (e.g.)`git_practice_run_1` Then run it again.

When doing manual practice, it is recommended to add three more steps `git status` Check the status item by item `git reflog` View the submission trajectory `git branch -d feature-a` Clear the branches.

## A.4 Self-Test Questions and Answers

**Table A-2 Self-Test Questions**

| "Number" | Title |
|------|------|
| Q1 | A new one has been created `hello.txt`, ` git status `"Display` Untracked files`. Which two commands are needed in sequence to make it enter history? |
| Q2 | `git add a.txt` Later, I changed my mind but still wanted to keep the file content. Which command should I use? |
| Q3 | There is a mistake in the description in the submitted changes and they haven't been pushed yet. How can I modify the description without adding a new submission? |
| Q4 | `git reset --soft `, `--mixed `, `--hard` What are the differences in workspace files? |
| Q5 | "Execution"`git reset --hard` Only later did I remember that I had lost a submission. How can I retrieve it? |
| Q6 | Prompt when pushing `Updates were rejected` What are the most common causes and the standard handling sequence? |
| Q7 | Merging occurs `<<<<<<< HEAD` What are the complete processing steps when marking? |
| Q8 | Temporary document `cache/` How to configure if you don't want to be followed? What if one of the files has already been tracked? |
| Q9 | Halfway through the modification, I need to temporarily split the branch. I don't want to write a commit for the half-finished product. What command should I use? |
| Q10 | What is the first thing that a submission that has been pushed to the public repository contains a password? Why can't we just delete the current file and then submit? |

**Answer**

- **A1 **: `git add hello.txt ` Again`git commit -m "Instructions"`.
- **A2 **: `git restore --staged a.txt `(Old way of writing` git reset HEAD a.txt` ";" The content remains in the workspace.
- **A3 **: `git commit --amend -m "Correct instructions"`.
- **A4 ** None of the three change the position of the branch pointer outside the history. The difference lies in the subsequent area:`--soft ` Retain the temporary storage area and the working area`--mixed ` Clear the temporary storage area but retain the workspace.`--hard` Force the submission back to the target along with the workspace.
- **A5 **: `git reflog ` Find the lost submission number and then`git reset --hard this number`.
- **A6 ** Commits that exist remotely but not locally; First,`git pull --rebase ` Deal with possible conflicts and then`git push`.
- **A7 ** Edit the file, delete three conflict marks and write the final content →`git add file ` → ` git commit -m "merge:..."`; If one wants to give up the merger, then ` git merge --abort`.
- **A8 ** In `.gitignore`"Written in the middle ` cache/`; Those that have been tracked first ` git rm --cached file path`Submit again `.gitignore` It will not automatically stop tracking the included files.
- **A9 **: `git stash ` Put it away and come back when you're done`git stash pop` Retrieve.
- **A10 ** The first step is to immediately revoke and reset the leaked password or token. Because the old content still remains in the historical commit, simply deleting the current file and resubmitting cannot clear the plaintext in the history. It is necessary to rewrite the history and allow collaborators to retrieve it again.

 ---

# Appendix B: A Comprehensive List of Commonly Used Git Commands

 This appendix summarizes over 140 commonly used commands and parameters by purpose for daily reference and review. Each item provides the writing method, function and necessary security boundaries; Without elaborating on the internal principles, just talk about "when to type which one and what will happen after typing." Readers with no prior knowledge can first master the bolded commands in B.2 to B.6, and search for the rest as needed.

## B.1 Understand the general conventions of commands

The Git command is unified as `git <Subcommand>[Options] [Parameters]` The form, for example `git commit -m "Instructions"` In the `commit` It's a subcommand.`-m ` It's an option.`"Explanation"` It's a parameter.

**Table B-1 Command Writing Symbols and High-frequency Options**

| Symbols or options | Meaning |
|------------|------|
| `<"Content>` | Placeholders that must be replaced with true values are not entered, and the Angle brackets themselves are not input |
| `[Content` | The omitted part |
| `HEAD` | The latest commit of the current branch |
| `HEAD~1 `, ` HEAD~2` | The previous and previous submissions of the current submission;`HEAD^` Equivalent to `HEAD~1` |
| `Branch A... Branch B` | The commit range from fork A to B |
| `-m "Text"` | Just provide the submission instructions directly without opening the editor |
| `-a ` / `--all` | Involving all, all branches or all changes, the specific meaning varies with the subcommand |
| `-q ` / `--quiet` | Only output errors and hide success information |
| `-v ` / `--verbose` | Output more detailed information |
| `-n ` / `--dry-run` | Only previewing what is to be done without actually carrying it out is suitable for testing dangerous commands first |
| `--` | Separate the option from the file path, used when the file name starts with a short dash or the path is ambiguous |

 Three on-demand help commands (choose any one to execute as needed):

```bash
# Choose any one of the purposes to execute. Do not type all three at once
git --version
git help commit
git commit -h
```

`git help subcommand ` Open the complete manual`git subcommand -h ` List the simplified parameter table directly in the terminal. Whenever you are not sure about the parameters of a command, run first`-h` There's no need to memorize.

## B.2 Installation Confirmation, Configuration and Initialization

**Table B-2 Configuration and Initialization Commands**

| Command | Function | Example or illustration |
|------|------|------------|
| `git --version` | Check the version and confirm that the installation was successful | Output `git version 2.x.x` |
| `git config --global user.name "name"` | Set the global submitter name only once | It only affects the current users of this machine |
| `git config --global user.email "mailbox"` | Set the global submitter email address only once | It is recommended that the registered email address be consistent with that of the hosting platform |
| `git config --global init.defaultBranch main` | The default branch name of the new repository is set as `main` | Avoid the default version of the old one `master` |
| `git config --global core.quotepath false` | The Chinese file names are displayed normally | Otherwise, output "escapes" |
| `git config --global core.autocrlf input` | Unify line breaks to reduce cross-platform false positives | Windows Pure Windows team available `true` |
| `git config --global --list` | List the global configuration | Check if the Settings have been successful |
| `git config --get user.name` | View the value of a certain configuration | "Remove"`--global` You can view the current warehouse value |
| `git config --unset user.name` | Delete a certain configuration | add `--global` Delete global items |
| `git config --global --edit` | Modify the configuration file directly with the editor | Suitable for batch adjustment |
| `git config --global alias.lg "log --oneline --graph --decorate --all"` | Give short aliases to long commands | After that, input `git lg` Just right |
| `git init` | Create a repository in the current directory | "Generate hidden `.git` Directory |
| `git init -b main` | Initialize and explicitly specify the branch as `main` | Does not rely on the global default branch configuration |
| `git config user.name "name"` | Only set the name for the current warehouse | "Remove"`--global` It takes effect partially. |

 For the first installation on a daily basis, only the first four configurations in the table need to be executed. After that, when changing projects, there is no need to repeatedly set global items.

## B.3 View status, history, differences and search

**Table B-3 View Class Commands**

| Command | Function | Common variants |
|------|------|----------|
| `git status` | Check the status of the workspace and the staging area | `git status -s` Output one streamlined line per line |
| `git log` | List the submissions in reverse chronological order | According to the `q` Exit page |
| `git log --oneline` | Each submission should be pressed into a single line | Display the short number and description |
| `git log --oneline --graph --decorate --all` | Graphically display the history of all branches | It is most intuitive to see through forking and merging |
| `git log -n 5` | Just look at the last five | The numbers can be modified. |
| `git log --author=" Zhang"` | Filter by author | The keywords do not have to match exactly |
| `git log --since="2026-01-01"` | Only look at submissions after a certain date | Available for matching `--until` |
| `git log --grep="fix"` | Search according to the submission instructions | Case sensitivity is acceptable `-i` |
| `git log --stat` | Each submission should be accompanied by the modified documents and line count statistics | Quickly check the scale of the changes |
| `git log --follow file name` | Track the history of individual files (including name changes) | Check when a certain document was modified |
| `git log - File name` | Only look at the submissions related to this document | Attention `--` Cannot be omitted |
| `git diff` | The difference between the work area and the temporary storage area | It is most commonly used without parameters |
| `git diff --staged` | The difference between the temporary storage area and the last submission | For review before submission; Old writing style `--cached` |
| `git diff HEAD` | All the differences between the workspace and the last submission | Including both not temporarily stored and temporarily stored |
| `git diff HEAD~1` | The difference between the current workspace and the previous submission | It can be compared with any historical point by changing to a number |
| `git diff branch A.. Branch B` | Compare the differences between the two branches | Two submission numbers are also accepted |
| `git diff --stat` | Only display the summary of the modified files and the number of lines | Do not expand the line-by-line content |
| `git diff --word-diff` | Display differences by word rather than by line | Only a few words were changed for a long sentence |
| `git show commit number` | Check the instructions for a certain submission and make line-by-line changes | `git show HEAD` Look at the most recent one |
| `git show commit number: File name` | View the file content in a certain historical submission | Do not modify the current workspace |
| `git blame file name` | Display the last modifier and submission number line by line | Identify who changed a certain line of work |
| `git shortlog -sn` | Count the number of submissions by author | `-s ` Omitted instructions`-n` Sort by number of times |
| `git reflog` | View all the movement records of the local HEAD | Retrieve the wrongly reset submission |
| `git grep "Key words"` | Search for text in the current version of the file content | Faster than system search and only searches for tracked files |

## B.4 Tracking, temporary storage, submission and file operations

**Table B-4 Modification and Submission Class Commands**

| Command | Function | Example or boundary |
|------|------|------------|
| `git add file name` | Put the changes to the specified file into the temporary storage area | Multiple file names can be written at once |
| `git add.` | Add all the changes to the current directory and its subdirectories | It's ready first.`.gitignore` Frequently used |
| `git add -A` | Add all the changes (including deletions) to the entire repository | with `git add --all` Equivalent |
| `git add -u` | Only add changes and new deletions to the tracked files | Do not put away new files that have not been tracked |
| `git add -p` | Ask each block one by one whether it is temporarily stored, and only a part of it can be modified | It is very useful when you have revised a large section but only want to submit one line |
| `git commit -m "Instructions"` | Submit the content of the temporary storage area officially | The most commonly used submission writing method |
| `git commit -am "Instructions"` | Skip `git add` Submit the changes to the tracked files directly | Invalid for new files that have not been tracked |
| `git commit --amend -m "New instructions"` | Replace the last submission with new instructions and new temporary content | Only for local submissions that have not yet been pushed |
| `git commit --amend --no-edit` | Submit the supplementary documents to the last item and keep the original instructions | First,`git add missed files` |
| `git rm file name` | Delete files from the workspace and save them to the staging area | The disk files will be deleted together |
| `git rm --cached file name` | Only stop tracking and keep the files on the disk | Fill in the mistakenly added files `.gitignore` When used |
| `git mv Old name New name` | Rename the file and save it in the temporary storage area | Equivalent to `mv` after `git add` with `git rm` |
| `git restore file name` | Discard the changes that are not temporarily stored in the workspace | Irrevocable. Check before execution `git diff` |
| `git restore --staged file name` | Remove the files from the temporary storage area and retain their contents | Switch to a new repository without submission `git rm --cached` |
| `git restore --source=HEAD~1 file name` | Overwrite the workspace file with the previous submitted version | Only retrieve a single old file without modifying the historical pointer |
| `git clean -n` | Preview which untracked files will be deleted | add `-d` Includes untracked directories |
| `git clean -fd` | Truly delete untracked files and directories | Irrecoverable and never used in important directories |

## B.5 Undo, Rollback, Temporary Storage and Transfer Submission

**Table B-5 Undo and Restore Commands**

| Command | Function | Risk and Substitution |
|------|------|------------|
| `git reset --soft HEAD~1` | Undo the last submission and leave the changes in the staging area | The content is not lost and it is suitable for reorganizing and resubmitting |
| `git reset HEAD~1` | Default `--mixed` Undo the submission and return the changes to unprovisioned | Do not lose the content of the workspace |
| `git reset --hard HEAD~1` | Undo the submission and discard the changes to the workspace and staging area | High risk. Unsubmitted content cannot be retrieved |
| `git reset --hard commit number` | Push both the branch pointer and the workspace back to the specified commit | The submitted part is available `reflog`"Retrieve" |
| `git reset file name` | Remove a single file from the staging area | Equivalent to `git restore --staged file name` |
| `git revert commit number` | Generate a reverse commit to offset the specified commit | It does not change the existing history and is suitable for the content that has been pushed |
| `git revert --no-edit commit number` | Use the default instructions to directly complete "revert" | Do not open the editor |
| `git revert --continue ` / `--abort` | Continue/abandon revert after conflict resolution | Unlike merge conflict handling, there is no need for manual commit |
| `git reflog` | List the movement trajectory of the HEAD and the corresponding number | Retrieve the reset commit |
| `git stash` | Collect the unsubmitted changes of the tracked files | By default, new files that have not been tracked are not included |
| `git stash push -m "Temporarily collapse"` | The changes should be folded with instructions for easy identification in the future | Recommended writing style |
| `git stash -u` | Put it away along with the untracked files | Excluding the blanket `.gitignore` Ignored files |
| `git stash list` | List all stash entries | Form as `stash@{0}` |
| `git stash show -p stash@{0}` | Check the specific content of a certain stash | Confirm before retrieving |
| `git stash pop` | Retrieve the most recent stash and delete this entry | Conflicts may occur when the workspace is not clean |
| `git stash apply stash@{0}` | Retrieve the specified entry but keep it in the list | Suitable for multiple trials of the same modification |
| `git stash drop stash@{0}` | Delete the specified stash entry | It cannot be restored after deletion |
| `git stash clear` | Empty all stash | Irrecoverable |
| `git cherry-pick commit number` | Move a single commit from another branch to the current branch | Just move this one and do not merge the entire branch |
| `git cherry-pick --continue ` / `--abort` | Continue/Abandon cherry-pick after conflict resolution | Make sure the work area is clean before operation |

## B.6 Remote and network synchronization

**Table B-6 Remote Class Commands**

| Command | Function | Example or illustration |
|------|------|------------|
| `git remote -v` | List all remote aliases and addresses | "Display `fetch` with `push` Two addresses |
| `git remote add alias address` | Add remote repository | The convention is to name the primary remote as `origin` |
| `git remote set-url alias new address` | Modify the remote address | It is used when switching from HTTPS to SSH |
| `git remote remove alias` | Delete the remote association | Only delete the local configuration, not the website repository |
| `git remote rename old name and new name` | Rename the remote alias | For example `origin` change `upstream` |
| `git remote show origin` | View the relationship between remote branches and traces | Used when checking push targets |
| `git ls-remote address` | Only list the remote branches and labels | Do not download content and do not touch the local repository |
| `git clone address` | Copy the remote repository completely to the local machine | Automatically complete init and associate `origin` |
| `git clone address directory name` | Clone and specify the local folder name | Instead of writing the directory name, use the warehouse name |
| `git clone -b branch name address` | After cloning, switch directly to the specified branch | By default, the remote default branch is cloned |
| `git clone --depth 1 address` | Only take the most recent submission (shallow cloning) | The history is incomplete and not suitable for further maintenance |
| `git fetch` | Download the latest remote records without modifying the files in the workspace | The first step towards the safest synchronization |
| `git fetch --prune` | Download and clean up the local invalid remote branch records | Used when deleting branches remotely |
| `git fetch upstream` | Only by name `upstream` Remote download | Fork synchronizes the standard action upstream |
| `git pull` | Download and merge into the current branch | Equivalent to `fetch` add `merge` |
| `git pull --rebase` | After downloading, connect the local submission to the remote submission | History is more linear and suitable for synchronization before collaboration |
| `git pull origin main` | Specify from `origin` the `main` Pull to the current branch | It is often used when upstream tracking is not set |
| `git push` | Upload the tracking remote that has been set for the current branch | Needs to be done first `push -u` Establish tracking |
| `git push -u origin main` | The first push and local `main` Associated with `origin/main` | Then directly `git push` Just right |
| `git push --dry-run` | Preview which submissions will be pushed and do not actually upload | Confirm before large-scale push notifications |
| `git push --tags` | Push all local tags | The label is not included by default `push` Upload |
| `git push origin v1.0` | Only push the specified tags | It is often used when releasing versions |
| `git push origin --delete branch name` | Delete the remote branch | First, confirm that the merger has been completed, and then notify the collaborators |
| `git push --force-with-lease` | Overwrite the remote branch only when no new commits are made by others at the remote end | Substitute for danger `push --force` |

## B.7 Branching, Merging, Base Changing and Labeling

**Table B-7 Branch and Tag Class Commands**

| Command | Function | Example or illustration |
|------|------|------------|
| `git branch` | List the local branches, with the current branch marked by an asterisk | Adding a name at the end creates a branch |
| `git branch -a` | List all local and remote branches | `origin/main` It is the remote position during the last synchronization |
| `git branch -r` | Only list remote branches | |
| `git branch -v` | Display the last commit of each branch | Quickly distinguish the progress of each branch |
| `git branch-d branch name` | Delete the merged branches | Failure to merge will result in rejection, which is a secure deletion |
| `git branch-d branch name` | Forcibly delete branches without checking whether they are merged | Unmerged submissions may thus be lost |
| `git branch-m new name` | Rename the current branch | When pushed to a remote location, the old remote branch also needs to be deleted synchronously |
| `git branch --merged` | List the branches that have been merged into the current branch | Used for cleaning up completed functional branches |
| `git branch --no-merged` | List the branches that have not yet been merged into the current branch | Prevent accidental deletion of unmerged work |
| `git switch branch name` | Switch to the specified branch | New recommended writing style |
| `git switch -c branch name` | Create and switch to a new branch immediately | The most commonly used method for creating branches |
| `git switch -c New branch starting point` | Open a new branch from the specified commit or branch | Such as `git switch -c fix main` |
| `git switch --detach commit number` | Break away from the branch and directly view a certain historical commit | Just view. Do not submit directly here |
| `git checkout branch name` | The old version switches the branch writing method | with `switch` Equivalent |
| `git checkout -b branch name` | The old version creates and switches the branch writing style | with `switch -c` Equivalent |
| `git checkout -- File name` | The old version discarded the workspace and changed the writing style | Recommended to switch to `git restore file name` |
| `git merge branch name` | Merge the specified branch into the current branch | Conflicts may be triggered and handled in accordance with Section 6.4 |
| `git merge --no-ff branch name` | Even if fast-forwarding is possible, generate a merge commit | Keep a record of "having done a merger once" |
| `git merge --abort` | Abandon the merge that has not yet been submitted | A fallback option in times of conflict and chaos |
| `git merge --continue` | Conflict resolution `git add` Then continue the merger | |
| `git rebase baseline branch` | Replace the commit of the current branch after the baseline branch | Only rewrite the local commits that have not yet been shared |
| `git rebase -i HEAD~3` | Interactively organize the last 3 submissions (merge and modify instructions) | Advanced usage: Do not rewrite the submitted items that have been pushed |
| `git rebase --continue ` / `--skip ` / `--abort` | Continue/Skip the current commit/abandon the base change after the conflict | Conflict resolution comes first `git add` |
| `git tag` | List all the tags | Sorted alphabetically |
| `git tag v1.0` | Attach a lightweight label to the current submission | The label merely points to the submitted name |
| `git tag-a v1.0-m "The First Official Version"` | Create an annotation label with explanations and signatures | Release version recommendation |
| `git tag v1.0 commit number` | Submit a supplementary tag to a certain historical entry | The number is available.`git log --oneline` check |
| `git tag -d v1.0` | Delete the local tag | The remote tag is needed `push origin --delete v1.0` |
| `git worktree add.. / Directory branch name` | Check out another branch simultaneously in another directory | No need to repeat `switch` Then two branches can be processed in parallel |
| `git worktree list ` / ` remove.. / Directory` | List/Remove additional working directories | The main working directory is not affected |

## B.8 Investigation, archiving and offline transmission

**Table B-8 Troubleshooting and Tool-type Commands**

| Command | Function | Example or illustration |
|------|------|------------|
| `git bisect start` | Enable binary search to locate the commit that introduces the problem | Suitable for "used to work but now broken" |
| `git bisect bad` | Mark the current version as having issues | Then `git switch` To an old version |
| `git bisect good` | Mark the current version as normal | Git automatically performs binary search switching and repeats the marking until the location is determined |
| `git bisect reset` | End the binary search and return to the original branch | It must be executed after the search is completed |
| `git fsck --lost-found` | Check the integrity of the object library and list the dangling commit | In extreme cases, retrieve objects without references |
| `git gc` | Compress and clean up objects inside the warehouse | Git will execute automatically and generally does not require manual operation |
| `git archive --format=zip -o out.zip HEAD` | Export not included `.git` A clean compressed package of history | Send to those who do not need the warehouse history |
| `git archive --format=tar.gz -o out.tar.gz v1.0` | Export the specified version by label | Commonly used packaging and release |
| `git bundle create repo.bundle --all` | Package the entire warehouse into a single offline file | It can be transmitted via a USB flash drive or email when there is no network connection |
| `git clone the repo.bundle directory` | Restore the repository from the bundle file | Support a complete commit and branch history |

## B.9 Recommended aliases and Dangerous Command red lines

 When repeatedly entering long commands every day, aliases can be used to shorten them. The following six are all read-only or low-risk aliases and can be configured line by line in sequence (press Enter after each line, and a new prompt will appear after each line is typed):

```bash
# Enter line by line in sequence. Press Enter after each line is typed
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.df diff
```

After configuration `git st` Equivalent to `git status`, ` git lg` Directly display the compact history with branch diagrams. Aliases only change the input length but not the command behavior.

**Table B-9 Dangerous Orders and Safety Alternatives**

| High-risk operation | Possible consequences | Safe alternative |
|------------|----------|----------|
| `git reset --hard` | Unsubmitted changes have been overwritten and cannot be retrieved | Let's take a look first `git status`"Change to ` reset --soft`or ` git stash` |
| `git clean -fd` | All untracked files have been deleted and cannot be recovered | First,`git clean -n` Preview and then confirm item by item |
| `git push --force` | Overwriting remote history may erase submissions from others | `git push --force-with-lease ` Or first`git pull --rebase` |
| Execute the pushed submission `rebase` / ` amend` | The history of the collaborator is inconsistent with that of the remote end | The revocation that has been pushed is uniformly used `git revert` |
| `git branch -D` | Discard the branch commits that have not yet been merged | Use it first `git branch -d`; It is necessary to use it before forced deletion ` git log branch name`Confirm the content |
| "Delete directly `.git` Directory | All history vanished in an instant | When it's time to start over, first `git bundle` Or copy the entire folder as a backup |

 ---

# Appendix 1: Command Summary Table and Data Index

## L.1 Quick search by scene

**Table L-1: A Quick Look at Common Commands on One Page**

| Scene | Command |
|------|------|
| Installation confirmation | `git --version` |
| Set the identity for the first time | `git config --global user.name "name"`, ` git config --global user.email "mailbox"` |
| View configuration | `git config --global --list` |
| New warehouse | `git init` |
| Check the status | `git status` |
| Tracking file | `git add file `, ` git add.`, ` git add -A` |
| Official archive | `git commit -m "Instructions"` |
| View history | `git log --oneline --graph --decorate` |
| View the differences | `git diff `, ` git diff --staged `, ` git show number` |
| Discard untemporarily stored changes | `git restore file` |
| Revoke the temporary storage | `git restore --staged file` |
| Modify and submit finally | `git commit --amend -m "New instructions"` |
| "Revert to history" | `git reset --soft/--mixed/--hard number` |
| Retrieve lost submission | `git reflog `, ` git reset --hard number` |
| Undo the pushed submission | `git revert number` |
| Ignore the rule | "Editor `.gitignore`; The tracking file has been used ` git rm --cached file` |
| Associated remote | `git remote add origin address `, ` git remote -v` |
| Upload | `git push `, ` git push -u origin main` |
| Download and merge | `git pull `, ` git pull --rebase` |
| Download only, do not merge | `git fetch` |
| Copy the entire remote repository | `git clone address` |
| View branches | `git branch `, ` git branch -a` |
| Establish and cut branches | `git switch -c branch name `, ` git switch branch name` |
| Merge branches | `git merge branch name `, ` git merge --abort` |
| Delete the branch | `git branch-d branch name` |
| Temporarily fold up the changes | `git stash `, ` git stash pop` |
| Tag the version | `git tag v1.0 `, ` git push origin v1.0` |

## 1.2 Official and Recommended Materials

 Sorted by the purpose of review, all are primary materials that can be compared for a long time:

1. Pro Git Chinese Book (Free Online Version): From the basics to internal principles, the most comprehensive coverage.https://git-scm.com/book/zh/v2
2. Git Official Command Manual: All parameters and behaviors of each command.https://git-scm.com/docs
3. Git Official Beginner's Guide (English): Simple Installation and Initial Configuration.https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
4. GitHub Skills Interactive Course: Practice Repositories, branches and PR Step by step in the browser.https://skills.github.com
5. GitHub Docs Chinese documentation: Remote Repository, PR, Token and SSH Configuration.https://docs.github.com/zh
6. Gitee Help Center: Domestic platform database building, SSH key and push guidance.https://help.gitee.com
7. Official Instructions for GitHub Desktop: Introduction to Graphical Interface.https://docs.github.com/zh/desktop
8. List of official Git GUI tools: Client indexes for various platforms.https://git-scm.com/downloads/guis
9. Atlassian Git Tutorial: Illustrated Branch Strategy and Collaboration Process (English)https://www.atlassian.com/git/tutorials
10. Oh Shit, Git! ? ! Emergency quick search by "What did I mess up?" (English).https://ohshitgit.com

## References

[1] Chacon S, Straub B. Pro Git. 2nd ed. Apress, 2014. https://git-scm.com/book/en/v2
[2] Git Project. Git Documentation: git-STATUS(1), git-RESTORE(1), git-RESET(1), git-REFLOG(1). https://git-scm.com/docs
[3] GitHub, Inc. GitHub Docs: Connecting to GitHub with SSH. https://docs.github.com/en/authentication/connecting-to-github-with-ssh
[4] GitHub, Inc. GitHub Docs: Managing personal access tokens. https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[5] GitHub, Inc. Hello World: Creating a Pull Request. https://docs.github.com/en/get-started/using-github/github-flow
[6] Git Project. gitignore(5) — Specifies intentionally untracked files to ignore. https://git-scm.com/docs/gitignore
[7] Gitee.SSH public key Configuration and repository Push Help documentation.https://help.gitee.com
[8] Git Project.gitattributes (5)/core.autocrlf documentation.https://git-scm.com/docs/git-config
[9] GitHub, Inc. Git Cheat Sheet (Official Cheat Sheet).https://education.github.com/git-cheat-sheet-education.pdf
[10] git Project.Git-filter-Repo Project Documentation (Clearing sensitive historical Information).https://github.com/newren/git-filter-repo

 ---

## General Catalogue

- [Git Usage Tutorial (Complete Version for Zero Basis)](#git-usage-tutorial-complete-version-for-zero-basis)
  - [Guide](#guide)
    - [How to read this tutorial](#how-to-read-this-tutorial)
- [The first article starts with getting to know computers and documents](#the-first-article-starts-with-getting-to-know-computers-and-documents)
  - [1.1 Files, Folders and suffixes](#11-files-folders-and-suffixes)
  - [1.2 Path: Where exactly is the file placed](#12-path-where-exactly-is-the-file-placed)
  - [1.3 What is the command line and how to open it](#13-what-is-the-command-line-and-how-to-open-it)
  - [1.4 Three of the most basic command-line operations](#14-three-of-the-most-basic-command-line-operations)
  - [1.5 How to Read Code Blocks: Line by line, Optional, and the entire script](#15-how-to-read-code-blocks-line-by-line-optional-and-the-entire-script)
  - [1.6 Plain Text, Encoding and Editor](#16-plain-text-encoding-and-editor)
- [Article 2: What is Git and How to Install It](#article-2-what-is-git-and-how-to-install-it)
  - [2.1 File Management without Git](#21-file-management-without-git)
  - [2.2 Three core concepts: Repository, Commit, snapshot](#22-three-core-concepts-repository-commit-snapshot)
  - [2.3 Installing Git](#23-installing-git)
  - [2.4 Identity Settings before the first use](#24-identity-settings-before-the-first-use)
  - [2.5 Three areas and four states](#25-three-areas-and-four-states)
- [The third one is submitted locally for the first time](#the-third-one-is-submitted-locally-for-the-first-time)
  - [Introduction Three](#introduction-three)
  - [3.1 Create an exercise directory and initialize it](#31-create-an-exercise-directory-and-initialize-it)
  - [3.2 Check Status:`git status`](#32-check-statusgit-status)
  - [3.3 Add a temporary storage area:`git add`](#33-add-a-temporary-storage-areagit-add)
  - [3.4 Submission:`git commit`](#34-submissiongit-commit)
  - [3.5 View History:`git log`](#35-view-historygit-log)
  - [3.6 Modify the file, understand the differences, and resubmit](#36-modify-the-file-understand-the-differences-and-resubmit)
  - [3.7 How to write the submitted information](#37-how-to-write-the-submitted-information)
- [Part IV: Withdrawal and Regret Medicine](#part-iv-withdrawal-and-regret-medicine)
  - [4.1 Discard the modifications that have not been temporarily stored in the workspace](#41-discard-the-modifications-that-have-not-been-temporarily-stored-in-the-workspace)
  - [4.2 Remove the files from the temporary storage area](#42-remove-the-files-from-the-temporary-storage-area)
  - [4.3 Modify the last submission](#43-modify-the-last-submission)
  - [4.4 Rollback to History Commit:`git reset` Three modes](#44-rollback-to-history-commitgit-reset-three-modes)
  - [4.5 Retrieve the "Unreturned" submission:`git reflog`](#45-retrieve-the-unreturned-submissiongit-reflog)
  - [4.6 Safely Undo an old Commit:`git revert`](#46-safely-undo-an-old-commitgit-revert)
  - [4.7 Ignore files:`.gitignore`](#47-ignore-filesgitignore)
- [Article Five: Remote Warehouse and Internet Collaboration](#article-five-remote-warehouse-and-internet-collaboration)
  - [5.1 Local and Remote: How to Synchronize two copies](#51-local-and-remote-how-to-synchronize-two-copies)
  - [5.2 Select a hosting platform and build a warehouse](#52-select-a-hosting-platform-and-build-a-warehouse)
  - [5.3 HTTPS and SSH: The Differences between the Two Connection Methods](#53-https-and-ssh-the-differences-between-the-two-connection-methods)
  - [5.4 Associate the remote repository](#54-associate-the-remote-repository)
  - [5.5 First Push](#55-first-push)
  - [5.6 Retrieve Remote Updates:`git fetch ` with`git pull`](#56-retrieve-remote-updatesgit-fetch--withgit-pull)
  - [5.7 Clone someone else's repository from scratch](#57-clone-someone-elses-repository-from-scratch)
  - [5.8 Switch to another computer and continue working](#58-switch-to-another-computer-and-continue-working)
  - [5.9 Create your own project and invite others to join](#59-create-your-own-project-and-invite-others-to-join)
    - [5.9.1 Path A: Invite collaborators to enter the same repository](#591-path-a-invite-collaborators-to-enter-the-same-repository)
    - [5.9.2 Path B: Public repository, waiting for others to Fork and then submit PR](#592-path-b-public-repository-waiting-for-others-to-fork-and-then-submit-pr)
  - [5.10 How can I join someone else's project](#510-how-can-i-join-someone-elses-project)
    - [5.10.1 Scenario A: Receiving an invitation from a collaborator and directly participating in the same warehouse](#5101-scenario-a-receiving-an-invitation-from-a-collaborator-and-directly-participating-in-the-same-warehouse)
    - [5.10.2 Scenario B: Participating in a public project through Fork without an invitation](#5102-scenario-b-participating-in-a-public-project-through-fork-without-an-invitation)
    - [5.10.3 Scenario C: Only wanting to download or view, not participating in modification](#5103-scenario-c-only-wanting-to-download-or-view-not-participating-in-modification)
    - [5.10.4 Six Common Pitfalls When Joining Someone else's Project](#5104-six-common-pitfalls-when-joining-someone-elses-project)
  - [5.11 How to choose between the two collaboration entry points](#511-how-to-choose-between-the-two-collaboration-entry-points)
- [Part Six: Branching and Merging](#part-six-branching-and-merging)
  - [6.1 What is a branch](#61-what-is-a-branch)
  - [6.2 View, Create and switch branches](#62-view-create-and-switch-branches)
  - [6.3 Work on the branch and merge back into the main branch](#63-work-on-the-branch-and-merge-back-into-the-main-branch)
  - [6.4 Conflict: Why Did the car crash occur and How to Solve It Step by Step](#64-conflict-why-did-the-car-crash-occur-and-how-to-solve-it-step-by-step)
  - [6.5 Delete and Clean up branches](#65-delete-and-clean-up-branches)
  - [6.6 Pull Requests and Merge Requests (PR/MR)](#66-pull-requests-and-merge-requests-prmr)
  - [6.7 Common Branch Conventions](#67-common-branch-conventions)
- [Article 7: How to Use It Every Day](#article-7-how-to-use-it-every-day)
  - [7.1 Fixed cycle of personal projects](#71-fixed-cycle-of-personal-projects)
  - [7.2 Fixed cycle of team projects](#72-fixed-cycle-of-team-projects)
  - [7.3 Self-check Checklist before submission](#73-self-check-checklist-before-submission)
  - [7.4 Comparison of Graphical interface Tools with Command Lines](#74-comparison-of-graphical-interface-tools-with-command-lines)
  - [7.5 Common Supplementary Commands](#75-common-supplementary-commands)
- [Article 8 Error Reporting and Accident Handling](#article-8-error-reporting-and-accident-handling)
  - [8.1 Understand the three-step method of error reporting](#81-understand-the-three-step-method-of-error-reporting)
  - [8.2 Common Error Diagnosis Matrix](#82-common-error-diagnosis-matrix)
  - [8.3 First Aid Steps for four common types of Accidents](#83-first-aid-steps-for-four-common-types-of-accidents)
  - [8.4 How to explain the problem clearly when seeking help](#84-how-to-explain-the-problem-clearly-when-seeking-help)
- [Appendix A Terminology, Misconceptions and Exercises](#appendix-a-terminology-misconceptions-and-exercises)
  - [A.1 Terminology Comparison](#a1-terminology-comparison)
  - [A.2 Common Misunderstandings for Beginners](#a2-common-misunderstandings-for-beginners)
  - [A.3 30-minute hands-on practice](#a3-30-minute-hands-on-practice)
  - [A.4 Self-Test Questions and Answers](#a4-self-test-questions-and-answers)
- [Appendix B: A Comprehensive List of Commonly Used Git Commands](#appendix-b-a-comprehensive-list-of-commonly-used-git-commands)
  - [B.1 Understand the general conventions of commands](#b1-understand-the-general-conventions-of-commands)
  - [B.2 Installation Confirmation, Configuration and Initialization](#b2-installation-confirmation-configuration-and-initialization)
  - [B.3 View status, history, differences and search](#b3-view-status-history-differences-and-search)
  - [B.4 Tracking, temporary storage, submission and file operations](#b4-tracking-temporary-storage-submission-and-file-operations)
  - [B.5 Undo, Rollback, Temporary Storage and Transfer Submission](#b5-undo-rollback-temporary-storage-and-transfer-submission)
  - [B.6 Remote and network synchronization](#b6-remote-and-network-synchronization)
  - [B.7 Branching, Merging, Base Changing and Labeling](#b7-branching-merging-base-changing-and-labeling)
  - [B.8 Investigation, archiving and offline transmission](#b8-investigation-archiving-and-offline-transmission)
  - [B.9 Recommended aliases and Dangerous Command red lines](#b9-recommended-aliases-and-dangerous-command-red-lines)
- [Appendix 1: Command Summary Table and Data Index](#appendix-1-command-summary-table-and-data-index)
  - [L.1 Quick search by scene](#l1-quick-search-by-scene)
  - [1.2 Official and Recommended Materials](#12-official-and-recommended-materials)
  - [References](#references)
  - [General Catalogue](#general-catalogue)
  - [Table directory](#table-directory)

## Table Directory

- Table 1-1 Common File Suffixes
- Table 1-2 Methods to Open the Terminal
- Table 1-3 Directory Operation Commands
- Table 2-1 Comparison between Copied Folders and Git
- Table 2-2 Installation Methods of Each System
- Table 2-3 Three regions and Corresponding Commands
- Table 3-1 `git status` Common Output Interpretation
- Table 4-1 `git reset` Comparison of the three modes
- Table 4-2 `.gitignore` Common rule writing methods
- Table 4-3 Quick Check Matrix for Regret Medications
- Table 5-1 Common Code Hosting Platforms
- Table 5-2 Comparison between HTTPS and SSH
- Table 5-3 Quick Reference to Remote Synchronization Commands
- Table 5-4 Common Permission Levels
- Table 5-5 Two remote Aliases in the Fork scenario
- Table 5-6 Comparison of Inviting Collaborators with Fork plus PR
- Table 5-7 Comparison of Entry Names for the Three Platforms
- Table 6-1 The Meanings of Conflict Markers
- Table 7-1 Common Graphical Interface Tools
- Table 7-2 Comparison of command lines and interfaces for the same action
- Table 7-3 Quick Reference of Supplementary Commands
- Table 8-1 Common Errors and Their Handling
- Table A-1 High-frequency Terms for Beginners
- Table A-2 Self-Test Questions
- Table B-1 Command Writing Symbols and High-frequency Options
- Table B-2 Configuration and Initialization Commands
- Table B-3 View Class Commands
- Table B-4 Modification and Submission Class Commands
- Table B-5 Undo and Restore Commands
- Table B-6 Remote Class Commands
- Table B-7 Branch and Tag Class Commands
- Table B-8 Troubleshooting and Tool-type Commands
- Table B-9 Dangerous Orders and Safety Alternatives
