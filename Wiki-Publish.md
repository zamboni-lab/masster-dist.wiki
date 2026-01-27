# Wiki publish instructions (masster-dist)

This folder (`wiki/`) contains GitHub-Wiki-ready Markdown pages. To publish them into the `zamboni-lab/masster-dist` wiki:

## 1) Clone the wiki repo

GitHub wikis are git repos with a special suffix:

```bash
git clone git@github.com:zamboni-lab/masster-dist.wiki.git
```

## 2) Copy pages in

From the MASSter repo root:

```bash
cp -r wiki/* path/to/masster-dist.wiki/
```

On Windows PowerShell:

```powershell
Copy-Item -Recurse -Force wiki\\* ..\\masster-dist.wiki\\
```

## 3) Commit + push

```bash
cd masster-dist.wiki
git add .
git commit -m "Add MASSter tutorials"
git push
```

Notes:
- The file `_Sidebar.md` controls the left navigation in the wiki.
- The wiki uses page names based on filenames (e.g. `Home.md` → page `Home`).

