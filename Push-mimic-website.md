# Push mimic-website repo to live site

This page describes how the MIMIC website (http://mimic.physionet.org) is managed.

---

## Hugo

Hugo is a static site generator used to build the MIMIC website. It merges content files with a fixed template and generates flat HTML files for hosting. More details at: http://gohugo.io/

To use Hugo, either:
- Download the latest binary from the GitHub releases page (recommended for Windows), or
- Install via a package manager (e.g. `brew` or `apt-get`)

---

## Test the website

When inside the `mimic-website` folder, run:

```bash
hugo server
```

This hosts the website locally, usually at `localhost:1313`. Changes are automatically reflected while `hugo server` is running in the background.

---

## Push the changes to GitHub

Make small, modular commits and push all changes to GitHub before continuing.

---

## Set up live server (only needed once)

If you have never pushed to the live site before, a one-time setup is required:

- Add an SSH key for `webuser@webserver` — ask the sysadmin to add your public key
- Add the remote:

```bash
git remote add deploy webuser@webserver:mimic-website.git
```

---

## Push the changes to the live server

Once changes are committed and pushed to GitHub, deploy to the live server:

```bash
git push deploy
```