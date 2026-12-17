<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0c2231,100:10405a&text=My%20Coding%20Journal&fontColor=f2fbff&fontSize=46&fontAlignY=36&desc=Rebuilding%20my%20coding%20skills,%20one%20session%20at%20a%20time&descSize=17&descAlignY=57" width="100%" alt="My Coding Journal: rebuilding my coding skills, one session at a time">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Learning-in%20public-63cdf5?style=for-the-badge&labelColor=0c2231" alt="Learning in public">
  <img src="https://img.shields.io/badge/Git-basics-63cdf5?style=for-the-badge&logo=git&logoColor=white&labelColor=0c2231" alt="Git basics">
  <img src="https://img.shields.io/badge/SQL-next-63cdf5?style=for-the-badge&labelColor=0c2231" alt="SQL next">
  <img src="https://img.shields.io/badge/Markdown-notes-63cdf5?style=for-the-badge&logo=markdown&logoColor=white&labelColor=0c2231" alt="Notes in Markdown">
</p>

<p align="center">
  <a href="#goals"><img src="https://img.shields.io/badge/Goals-10405a?style=for-the-badge" alt="Goals"></a>
  <a href="#entries"><img src="https://img.shields.io/badge/Entries-10405a?style=for-the-badge" alt="Entries"></a>
  <a href="#workflow"><img src="https://img.shields.io/badge/My%20Git%20workflow-10405a?style=for-the-badge" alt="My Git workflow"></a>
</p>

I'm rebuilding my coding skills. After each session I write down what I learned, in one small file per day.

<a id="goals"></a>

## 🎯 Goals

- Practise coding regularly and build the habit.
- Learn the languages on my roadmap.
- Build projects and keep track of my progress here.

<a id="entries"></a>

## 📅 Entries

| Day | What I learned |
|:--|:--|
| [2 Nov 2026](2026-11-02.md) | Coding takes steady practice. Git basics: status, add, commit, push and pull. Branches and pull requests. A first look at SQL. |

<a id="workflow"></a>

## 🔁 My Git workflow

**Check → Select → Save → Get changes → Upload**

```powershell
git status                          # Check: what changed?
git add .                           # Select: take all changes
git commit -m "Add journal entry"   # Save them with a note
git pull --rebase origin main       # Get changes made on GitHub first
git push                            # Upload to GitHub
```

<details>
<summary><b>Working on a branch</b></summary>

A **branch** is a separate place to make changes without touching `main`.

```powershell
git fetch
git switch practice-readme
# make a small change, then:
git add .
git commit -m "Describe the change"
git push
```

On GitHub, open a pull request from the branch to `main`, check it, and merge it if it looks right.

</details>

<br>

<p align="center">
  Kept by Keagan · <a href="https://github.com/keaganfrr-03">more projects</a>
</p>
