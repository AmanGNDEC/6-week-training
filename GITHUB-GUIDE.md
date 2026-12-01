# Windows guide: publish your training diary on GitHub

This is a 12-step reference for Windows 10/11, GitHub Desktop and PowerShell. In chat, we will do **one step at a time** after you receive the ZIP. 

## 1. Download, validate and extract the ZIP

The archive is `AI-Powered-Fraud-Detection-System-6-Week-Training-Diary.zip`. Its single root folder is `Student-Project-Training-Diary`, containing six weekly folders, 30 daily Markdown drafts, `README.md`, `WEEKLY-SUMMARY.md` and this guide: **33 Markdown files**.

The assigned diary window is **22 June–31 July 2026**. Those dates organise reconstructed drafts; they are not verified attendance or activity records. Read and correct each entry against your own records before submission. Do not invent employer, supervisor, attendance, signatures or completed work. Retain the source-credit and AI-assistance disclosures.

These seven documentation commits use **the actual time you run them**. Assigned diary dates are draft labels, not historical Git timestamps. Nothing has been uploaded to your account.

Download the supplied ZIP first. Open PowerShell to validate and extract it. When prompted, paste its actual full path. Surrounding double quotes from Explorer's **Copy as path** are accepted.

```powershell
$ErrorActionPreference = 'Stop'
Get-Location
$ZipInput = (Read-Host 'Full path to the diary ZIP').Trim().Trim('"')
if (-not (Test-Path -LiteralPath $ZipInput -PathType Leaf)) { throw 'ZIP not found.' }
$DiaryZip = (Resolve-Path -LiteralPath $ZipInput).Path
if ((Split-Path -Leaf $DiaryZip) -ne 'AI-Powered-Fraud-Detection-System-6-Week-Training-Diary.zip') {
    throw 'Choose the supplied diary ZIP.'
}
$ExpectedFiles = @('README.md', 'WEEKLY-SUMMARY.md', 'GITHUB-GUIDE.md')
foreach ($Week in 1..6) {
    foreach ($DayInWeek in 1..5) {
        $Day = (($Week - 1) * 5) + $DayInWeek
        $ExpectedFiles += "Week-$Week/Day-$Day.md"
    }
}
Add-Type -AssemblyName System.IO.Compression.FileSystem
$Archive = [IO.Compression.ZipFile]::OpenRead($DiaryZip)
try {
    $Entries = @($Archive.Entries | Where-Object { $_.Name -ne '' })
    $ExpectedArchive = @($ExpectedFiles | ForEach-Object { "Student-Project-Training-Diary/$_" })
    $ActualArchive = @($Entries | ForEach-Object { $_.FullName.Replace('\', '/') })
    if ($Entries.Count -ne 33 -or @(Compare-Object $ExpectedArchive $ActualArchive).Count -ne 0) {
        throw 'ZIP contents differ from the expected 33 Markdown files. Stop and check the archive.'
    }
} finally { $Archive.Dispose() }
$ExtractParent = Join-Path ([IO.Path]::GetTempPath()) ('FraudShield-Diary-' + [guid]::NewGuid().ToString('N'))
Expand-Archive -LiteralPath $DiaryZip -DestinationPath $ExtractParent
$DiarySource = (Resolve-Path -LiteralPath (Join-Path $ExtractParent 'Student-Project-Training-Diary')).Path
Get-ChildItem -LiteralPath $DiarySource -Force
Write-Host "Extracted diary root: $DiarySource"
```

This checks every archive file name and extracts to a new temporary folder without overwriting earlier files.

Keep the printed extracted-root path. If PowerShell is restarted during installation, step 6 asks for this path again; do not rely on variables surviving a restart.

## 2. Create a new, empty GitHub repository

On GitHub, choose **New repository**, select your own account and enter your chosen repository name. `Student-Project-Training-Diary` is a suggestion, not an account or URL we have created. Choose private visibility unless your institution requires a public submission and you have reviewed the contents.

Leave **Add a README**, `.gitignore`, licence and template options unselected. Create the repository. This avoids a conflicting initial commit and preserves any existing project repository separately. Do not reuse a repository containing other work. ([GitHub repository creation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository))

Keep the new repository page open; its actual address is used later.

## 3. Install GitHub Desktop and check PowerShell Git

Install the Windows application from [GitHub Desktop](https://desktop.github.com/). The official installation guide supports Windows 10 64-bit or later. Open **PowerShell**, not Command Prompt, for the command blocks below. ([GitHub installation instructions](https://docs.github.com/en/desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop))

Desktop's bundled Git may not be available as the `git` command in PowerShell. Check separately; install Git for Windows only if missing:

```powershell
$ErrorActionPreference = 'Stop'
Get-Location
if (-not (Get-Command git -ErrorAction SilentlyContinue)) {
    if (-not (Get-Command winget -ErrorAction SilentlyContinue)) {
        throw 'Install Git for Windows from https://gitforwindows.org/, reopen PowerShell, then repeat this step.'
    }
    winget install --id Git.Git --exact --source winget
    if ($LASTEXITCODE -ne 0) { throw 'Git installation did not complete.' }
    throw 'Close and reopen PowerShell so PATH refreshes, then repeat this step.'
}
git --version
```

The version output confirms availability. After installation, reopen PowerShell to refresh PATH. No execution-policy change is needed. ([Microsoft WinGet install options](https://learn.microsoft.com/en-us/windows/package-manager/winget/install))

## 4. Sign in and confirm your identity

Sign in to GitHub Desktop using your own GitHub account and its browser sign-in flow. Under **File → Options → Git**, check your real name and the email associated with that account; a GitHub-provided private email is suitable. Do not copy somebody else's identity.

In PowerShell, inspect the identity Git will use:

```powershell
git config user.name
git config user.email
```

If either value is missing or wrong, correct the Git settings before committing and repeat these checks. Also check that the Windows clock and time zone are correct; the commits will use the actual current time.

## 5. Clone the repository

In Desktop, use **File → Clone repository**, refresh the GitHub.com list, select the repository you just created, choose a new local folder and clone it. Alternatively, use **Code → Open with GitHub Desktop** when that option is available. Sign in first. ([Official cloning instructions](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop))

Confirm **Current Repository** is the new diary repository. Use **Repository → Show in Explorer** and copy that folder's full path. Do not paste the ZIP path here, and do not select your existing application folder.

A new repository commonly uses `main`; the later commands detect the actual current branch instead of assuming it or renaming an existing branch.

## 6. Check the clone and copy the diary contents

Paste the clone path copied in step 5:

```powershell
$RepoInput = (Read-Host 'Full path to the NEW empty diary clone').Trim().Trim('"')
if (-not (Test-Path -LiteralPath $RepoInput -PathType Container)) { throw 'Clone folder not found.' }
$DiaryRepo = (Resolve-Path -LiteralPath $RepoInput).Path
if (-not (Test-Path -LiteralPath (Join-Path $DiaryRepo '.git'))) { throw 'This is not the clone root.' }
Set-Location -LiteralPath $DiaryRepo
Get-Location
$GitRoot = git rev-parse --show-toplevel
if ($LASTEXITCODE -ne 0) { throw 'Git repository check failed.' }
if ((Resolve-Path -LiteralPath $GitRoot).Path -ne $DiaryRepo) { throw 'Wrong repository root.' }
git remote -v
$DiaryBranch = (git symbolic-ref --quiet --short HEAD)
if ($LASTEXITCODE -ne 0 -or -not $DiaryBranch) { throw 'Select a normal branch in Desktop first.' }
$DiaryBranch = $DiaryBranch.Trim()
Write-Host "Actual branch: $DiaryBranch"
git show-ref --quiet
$RefStatus = $LASTEXITCODE
if ($RefStatus -eq 0) { throw 'This repository already has history. Use a fresh empty repository; do not rewrite it.' }
if ($RefStatus -ne 1) { throw 'Git could not inspect repository references. Stop and check the error.' }
$ExistingFiles = @(Get-ChildItem -LiteralPath $DiaryRepo -Force | Where-Object { $_.Name -ne '.git' })
if ($ExistingFiles.Count -gt 0) {
    $Backup = Join-Path (Split-Path -Parent $DiaryRepo) ('Diary-files-backup-' + [guid]::NewGuid().ToString('N'))
    New-Item -ItemType Directory -Path $Backup | Out-Null
    foreach ($Item in $ExistingFiles) { Copy-Item -LiteralPath $Item.FullName -Destination $Backup -Recurse }
    throw "Clone is not empty. Existing files were copied to $Backup. Use a fresh empty clone."
}
```

Check that `origin` belongs to the repository you created. The conditional backup protects unexpected files, including hidden ones; it does not change Git history. If any check stops, resolve that issue before continuing. ([Git branch-reference behaviour](https://git-scm.com/docs/git-symbolic-ref))

Now identify the extracted diary root from step 1. Keep this PowerShell window open for steps 6–11. Copy the **contents** of that root into the verified clone, avoiding an extra enclosing folder:

```powershell
$SourceInput = (Read-Host 'Full path to the extracted Student-Project-Training-Diary folder').Trim().Trim('"')
if (-not (Test-Path -LiteralPath $SourceInput -PathType Container)) { throw 'Extracted diary folder not found.' }
$DiarySource = (Resolve-Path -LiteralPath $SourceInput).Path
if (-not (Test-Path -LiteralPath (Join-Path $DiarySource 'README.md') -PathType Leaf)) { throw 'Select the extracted diary root, not its parent.' }
foreach ($Item in Get-ChildItem -LiteralPath $DiarySource -Force) {
    $Destination = Join-Path $DiaryRepo $Item.Name
    if (Test-Path -LiteralPath $Destination) { throw "Copy collision: $Destination. Nothing should be overwritten." }
}
foreach ($Item in Get-ChildItem -LiteralPath $DiarySource -Force) {
    Copy-Item -LiteralPath $Item.FullName -Destination $DiaryRepo -Recurse
}
```

## 7. Verify every copied file and review the drafts

Check all 33 Markdown files, all six weeks and all 30 daily names before committing:

```powershell
$ExpectedFiles = @('README.md', 'WEEKLY-SUMMARY.md', 'GITHUB-GUIDE.md')
foreach ($Week in 1..6) {
    foreach ($DayInWeek in 1..5) {
        $Day = (($Week - 1) * 5) + $DayInWeek
        $ExpectedFiles += "Week-$Week/Day-$Day.md"
    }
}
$ActualFiles = @(Get-ChildItem -LiteralPath $DiaryRepo -Recurse -File -Filter '*.md' |
    Where-Object { $_.FullName -notlike '*\.git\*' } |
    ForEach-Object { $_.FullName.Substring($DiaryRepo.Length + 1).Replace('\', '/') })
if ($ActualFiles.Count -ne 33 -or @(Compare-Object $ExpectedFiles $ActualFiles).Count -ne 0) {
    throw 'Expected exactly 33 Markdown files: 30 daily drafts and three root documents.'
}
foreach ($Week in 1..6) {
    if (@(Get-ChildItem -LiteralPath (Join-Path $DiaryRepo "Week-$Week") -File -Filter 'Day-*.md').Count -ne 5) {
        throw "Week-$Week must contain five daily files."
    }
}
Get-Location
git status --short
```

Review the drafts in your editor and Desktop's **Changes** view. Correct unsupported claims before committing. At the repository root you should see `README.md`, both other root documents and `Week-1` through `Week-6`. Keep the supplied ZIP outside the repository.

## 8. Create seven documentation commits now

Run this helper once, then run the seven calls individually. It refuses unexpected staged files, checks the working directory, prints the real current timestamp with `Get-Date`, and commits only the explicitly listed files. It never changes author or committer dates. Git commits record staged content, identity and time. ([Git commit reference](https://git-scm.com/docs/git-commit), [Desktop change review](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop))

```powershell
function Save-DiaryDraftCommit {
    param([string]$AssignedWindow, [string[]]$Files, [string]$Message)
    if ((Get-Location).Path -ne $DiaryRepo) { throw 'Return to the verified diary clone.' }
    $CurrentBranch = git symbolic-ref --quiet --short HEAD
    if ($LASTEXITCODE -ne 0 -or $CurrentBranch -ne $DiaryBranch) { throw 'The branch changed. Recheck it before committing.' }
    if ((Test-Path Env:GIT_AUTHOR_DATE) -or (Test-Path Env:GIT_COMMITTER_DATE)) {
        throw 'Date overrides are present. Stop and use a normal PowerShell session without historical date overrides.'
    }
    if (@(git diff --cached --name-only).Count -ne 0) { throw 'Unexpected staged files: review them in Desktop before continuing.' }
    foreach ($File in $Files) {
        if (-not (Test-Path -LiteralPath (Join-Path $DiaryRepo $File) -PathType Leaf)) { throw "Missing file: $File" }
    }
    Write-Host "Assigned diary window: $AssignedWindow (draft label, NOT commit date)"
    Get-Date -Format o
    git add -- $Files
    if ($LASTEXITCODE -ne 0) { throw 'Staging failed.' }
    $Staged = @(git diff --cached --name-only)
    if (@(Compare-Object $Files $Staged).Count -ne 0) { throw 'Staged files differ from this planned commit.' }
    git commit -m $Message
    if ($LASTEXITCODE -ne 0) { throw 'Commit failed. Read the error before continuing.' }
    git show -s --format='Commit %h%nAuthored: %aI%nCommitted: %cI%n%s' HEAD
}
```

**Commit 1 — assigned draft window 22–26 June 2026:** scope, source credit, requirements, environment, architecture and contracts; include the README.

```powershell
Save-DiaryDraftCommit -AssignedWindow '22-26 June 2026' -Files @('README.md','Week-1/Day-1.md','Week-1/Day-2.md','Week-1/Day-3.md','Week-1/Day-4.md','Week-1/Day-5.md') -Message 'docs: draft Week 1 scope and project contracts'
```

**Commit 2 — assigned draft window 29 June–3 July 2026:** CSV schema validation, aliases, deterministic debit rules, features and model eligibility.

```powershell
Save-DiaryDraftCommit -AssignedWindow '29 June-3 July 2026' -Files @('Week-2/Day-6.md','Week-2/Day-7.md','Week-2/Day-8.md','Week-2/Day-9.md','Week-2/Day-10.md') -Message 'docs: draft Week 2 CSV validation and debit rules'
```

**Commit 3 — assigned draft window 6–10 July 2026:** Isolation Forest signals, message context, local Ollama and structured output.

```powershell
Save-DiaryDraftCommit -AssignedWindow '6-10 July 2026' -Files @('Week-3/Day-11.md','Week-3/Day-12.md','Week-3/Day-13.md','Week-3/Day-14.md','Week-3/Day-15.md') -Message 'docs: draft Week 3 anomaly and local AI review'
```

**Commit 4 — assigned draft window 13–17 July 2026:** fallback handling, UI forms, CSV workflow and session reports.

```powershell
Save-DiaryDraftCommit -AssignedWindow '13-17 July 2026' -Files @('Week-4/Day-16.md','Week-4/Day-17.md','Week-4/Day-18.md','Week-4/Day-19.md','Week-4/Day-20.md') -Message 'docs: draft Week 4 fallback UI and session reports'
```

**Commit 5 — assigned draft window 20–24 July 2026:** statement, transaction, local-model and application tests; defensive handling.

```powershell
Save-DiaryDraftCommit -AssignedWindow '20-24 July 2026' -Files @('Week-5/Day-21.md','Week-5/Day-22.md','Week-5/Day-23.md','Week-5/Day-24.md','Week-5/Day-25.md') -Message 'docs: draft Week 5 tests and defensive handling'
```

**Commit 6 — assigned draft window 27–31 July 2026:** sample evaluation, browser walkthrough, temporary sharing, documentation and final review.

```powershell
Save-DiaryDraftCommit -AssignedWindow '27-31 July 2026' -Files @('Week-6/Day-26.md','Week-6/Day-27.md','Week-6/Day-28.md','Week-6/Day-29.md','Week-6/Day-30.md') -Message 'docs: draft Week 6 evaluation demo and final review'
```

**Commit 7 — summary of the full assigned draft window, 22 June–31 July 2026:** weekly summary and this Windows guide.

```powershell
Save-DiaryDraftCommit -AssignedWindow '22 June-31 July 2026' -Files @('WEEKLY-SUMMARY.md','GITHUB-GUIDE.md') -Message 'docs: add weekly summary and Windows GitHub guide'
git status --short
git log -7 --format='%h | %cI | %s'
```

The status should be empty. These are seven new documentation commits with today's real timestamps, not proof that development happened during the assigned window. If a command fails, stop; do not bypass it with a reset, force push or amended historical date.

## 9. Push to the actual repository

Return to Desktop and confirm **Current Repository** and **Current Branch** match your verified clone. Its History should show the seven commits. Choose **Publish branch** or **Push origin**, whichever Desktop offers for that branch. Complete any normal browser authentication using your own account.

Alternatively, use this PowerShell command instead of the Desktop push:

```powershell
Get-Location
if ((Get-Location).Path -ne $DiaryRepo) { throw 'Return to the verified diary clone before pushing.' }
$CurrentBranch = git symbolic-ref --quiet --short HEAD
if ($LASTEXITCODE -ne 0 -or $CurrentBranch -ne $DiaryBranch) { throw 'The branch changed. Recheck it before pushing.' }
git remote -v
git push --set-upstream origin $DiaryBranch
if ($LASTEXITCODE -ne 0) { throw 'Push did not finish. Keep the files and inspect the error.' }
```

This uses the detected branch name. Do not substitute an invented account URL. If the remote contains unexpected commits, stop and inspect the repository rather than overwriting them. ([Git push reference](https://git-scm.com/docs/git-push))

## 10. Verify online files and the default branch

Open **Repository → View on GitHub**. Select the actual uploaded branch. Confirm all six folders, 30 daily files and three root documents appear; open one daily file from every week. Check README links, draft notices and the weekly summary. The application itself is not included in this diary-only upload.

Confirm the uploaded branch is the intended default branch: check its **Default** label in GitHub's branch list. If another branch is shown, select the actual uploaded branch before inspecting files and review the repository's default-branch setting; do not rename or overwrite existing history.

## 11. Verify weekly history and actual upload activity

Open the repository's commits view. Confirm the seven documentation messages and current timestamps. In PowerShell, inspect both author and committer dates:

```powershell
Get-Location
if ((Get-Location).Path -ne $DiaryRepo) { throw 'Return to the verified diary clone before checking history.' }
git log -7 --format='%h%nAuthor date: %aI%nCommit date: %cI%n%s%n'
git status --short --branch
```

Treat the upload as verified only after the online files and history match. Copy the real browser URL for submission.

GitHub also records actual push/upload activity separately from Git's author and committer dates. Uploading these drafts now does not create June–July attendance or development evidence. Check the repository's **Activity** view for the real push event as well as checking commit dates. ([GitHub activity view](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/using-the-activity-view-to-see-changes-to-a-repository))

## 12. Clean up and keep a verified copy

Keep the original ZIP and verified clone as your backups. Once satisfied, you may remove only the uniquely named temporary extraction folder created in step 1 using File Explorer. Check its full path first; do not delete the clone, another project, or any conditional backup containing unexpected files.

For later factual corrections, edit the relevant Markdown file, review the change and make a new documentation commit. Preserve existing history. Never turn assigned diary dates into fabricated commit timestamps or attendance evidence.

If PowerShell closes, repeat path verification before using later blocks. For help, send the step number and error text without personal details or credentials. We will continue **one step at a time**.

