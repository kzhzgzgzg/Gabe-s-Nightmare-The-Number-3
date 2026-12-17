# GitHub repository workflow

Repository: https://github.com/kzhzgzgzg/Gabe-s-Nightmare-The-Number-3

Default branch: `main`.

## Working locally on Windows

1. Install Git for Windows.
2. Clone the repository:

```powershell
git clone https://github.com/kzhzgzgzg/Gabe-s-Nightmare-The-Number-3.git
cd Gabe-s-Nightmare-The-Number-3
```

3. Add source changes and documentation.
4. Review the changed files:

```powershell
git status
git diff
```

5. Commit and push:

```powershell
git add .
git commit -m "Describe the change"
git push
```

Complete GitHub sign-in through Git Credential Manager or the browser sign-in flow. Never paste a personal access token into chat or commit one to this repository.

## Project rules
- Keep project notes and release history in `docs/`.
- Update `docs/CHANGELOG.md` when a change is actually committed.
- Do not label an issue as fixed until it has been implemented and tested.
- Keep the only known-good Windows build backed up before testing a new build.
