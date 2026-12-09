<div align="center">

# ⚙️ GitHub Actions Lab

**Two CI/CD workflows: a build → test → deploy pipeline with job dependencies, and parallel testing on Ubuntu, Windows and macOS.**

### [▶ See the workflow runs](https://github.com/Faaiz-Ali-Ahmad/GitHubActionsLab-FaaizAliAhmad/actions) · [Browse the workflows](.github/workflows)

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000?logo=apple&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

</div>

## 1️⃣ Dependent jobs: build → test → deploy
[`dependent-jobs.yml`](.github/workflows/dependent-jobs.yml) runs on every **push to `master`**. Each job waits for the one before it with `needs`, so a failed build never reaches deploy.

```mermaid
flowchart LR
  P([push to master]) --> B[🔨 build] --> T[🧪 test] --> D[🚀 deploy]
```

| Concept | How it's used |
|---|---|
| `on: push` | Triggers the pipeline on pushes to `master` |
| `needs` | Enforces the order build → test → deploy |
| `runs-on` | Each job gets a fresh `ubuntu-latest` runner |

## 2️⃣ Multi-platform testing
[`multi-platform.yml`](.github/workflows/multi-platform.yml) runs on every **pull request to `master`**. Three independent jobs run **in parallel**, one per OS; each checks out the code, prints OS info, then writes a file and reads it back.

```mermaid
flowchart LR
  PR([pull request]) --> U[🐧 Ubuntu<br/>bash]
  PR --> M[🍎 macOS<br/>bash]
  PR --> W[🪟 Windows<br/>PowerShell]
```

| | Ubuntu / macOS | Windows |
|---|---|---|
| OS info | `uname -a` | `systeminfo \| findstr …` |
| Write a file | `echo … > os-test.txt` | `… \| Out-File os-test.txt` |
| Read it back | `cat os-test.txt` | `Get-Content os-test.txt` |
| Env variable | `$RUNNER_OS` | `$env:RUNNER_OS` |

## 🧗 Challenges and fixes
- **Hidden `.github` folder in the IDE:** NetBeans hides dot-folders, so I created them manually with *New → Folder*.
- **Windows commands differ from Linux/macOS:** switched to PowerShell equivalents (`systeminfo`, `Out-File`, `Get-Content`) instead of `uname` / `cat`.

## 🔁 Try it yourself
Fork the repo, then push a commit to `master` (workflow 1) or open a pull request (workflow 2), and watch the runs in the **Actions** tab.

See also: [Cross-Platform CI Lab](https://github.com/Faaiz-Ali-Ahmad/CrossPlatformLab-FaaizAliAhmad), a smaller Ubuntu vs Windows comparison.

---

<div align="center">

Made by **[Faaiz Ali Ahmad](https://github.com/Faaiz-Ali-Ahmad)** · [Portfolio](https://faaiz-ali-ahmad-portfolio.vercel.app) · [Pixel room](https://faaiz-ali-ahmad.github.io/) · [LinkedIn](https://www.linkedin.com/in/faaiz-ali-ahmad/) · [Let's collaborate](https://faaiz-ali-ahmad.github.io/Faaiz-Ali-Ahmad/)

</div>
