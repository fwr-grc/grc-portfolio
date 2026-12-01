# GRC Portfolio Starter Kit

Turn your GRC work into a real website you can put on your resume and LinkedIn. It updates itself every time you save a change, and you do not need to know how to code.

**Time needed:** about 30 minutes the first time.
**You need:** a free GitHub account (github.com) and a web browser. Nothing to install.

---

## What you get

- A ready-made portfolio website with a home page, project pages and a templates page
- A **filled-out example project** so you can see what a finished write-up looks like
- **Two blank project templates**: one for a project where you built something (automation), and one for a project where you did GRC analysis (no coding needed)
- An **automatic publisher** (a GitHub Action) so you never run a build step
- A `.gitignore` that helps keep passwords, keys and secrets out of a public repo

## Words you will see (plain English)

| Word | What it means |
|------|---------------|
| **Repository (repo)** | A folder for your project that lives on GitHub. Your website is built from it. |
| **Commit** | Saving a change, with a short note about what you changed. |
| **Push** | Sending your saved changes to GitHub. |
| **GitHub Pages** | GitHub's free service that turns your repo into a live website. |
| **GitHub Action** | A small robot that rebuilds your site every time you save a change. |
| **Markdown (`.md`)** | Plain text with simple symbols. `#` makes a heading, `**bold**` makes bold text. |

---

## Set it up (browser only, no Git needed)

Tick each box as you go.

### Step 1. Make your repository (3 minutes)
- [ ] Sign in at github.com, click the **+** at the top right, then **New repository**.
- [ ] Name it something like `grc-portfolio`.
- [ ] Choose **Public**. (GitHub Pages is free only for public repositories.)
- [ ] Click **Create repository**.

### Step 2. Upload this kit (5 minutes)
- [ ] Unzip this kit on your computer. You will see this setup guide (a PDF) and a folder named **`grc-portfolio-starter`**.
- [ ] **Turn on hidden files first.** Two files in the kit start with a dot (`.github` and `.gitignore`), and most computers hide those. If they stay hidden, they get left out of the upload.
  - Mac: open the folder in Finder and press **Cmd + Shift + .** (the period key).
  - Windows: in File Explorer choose **View → Show → Hidden items**.
- [ ] On your new repo page, click **uploading an existing file** (or **Add file → Upload files**).
- [ ] Open the **`grc-portfolio-starter`** folder. Select **everything inside it**, including `.github` and `.gitignore`, and drag it into the browser. Do not drag the `grc-portfolio-starter` folder itself, and do not upload the PDF.
- [ ] Click **Commit changes**.

> **Check this:** open your repo and make sure you see both `.github` and `.gitignore` in the file list.
> - **`.github` missing?** Use **Add file → Create new file**, type `.github/workflows/deploy.yml` as the file name, paste in the contents of `COPY_THIS_deploy.yml.txt` from the kit, and click **Commit changes**.
> - **`.gitignore` missing?** Use **Add file → Upload files**, drag in just the `.gitignore` file, and click **Commit changes**. This file helps keep passwords and keys out of your public repo, so do not skip it.

### Step 3. Let the robot build your site (2 minutes)
- [ ] Click the **Actions** tab in your repo.
- [ ] You should see a run called **Deploy Portfolio to GitHub Pages**. Wait for a green check. It takes 1 to 2 minutes.
- [ ] If you see a red X, go to **Something went wrong?** at the bottom of this page.

### Step 4. Turn on your website (2 minutes)
- [ ] Go to **Settings → Pages**.
- [ ] Under **Build and deployment**, set **Source** to **Deploy from a branch**.
- [ ] Set the branch to **gh-pages** and the folder to **/ (root)**, then click **Save**.
- [ ] Wait about a minute and refresh. GitHub shows your address at the top of that page. It looks like `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.

> If `gh-pages` is not in the branch list, the Action in Step 3 has not finished or did not succeed. Fix that first.

### Step 5. Make it yours (15 minutes)
Edit files right in your browser. Open a file in your repo, click the **pencil icon**, make your change, then click **Commit changes**. Your site updates 1 to 2 minutes later.

- [ ] **`mkdocs.yml`**: change `site_name` to your name, and `site_url` to the address from Step 4.
- [ ] **`docs/index.md`**: replace the bracketed `[like this]` text with your own. The file shows what to write in each place.
- [ ] **Your first project**: see **Your first project** below.
- [ ] **Remove the examples** before you share your link: see **Delete the examples** below.

You now have a live portfolio. Put the link on your LinkedIn and resume.

---

## Your first project

Use whichever template fits what you have really done:

| If you... | Use this file |
|-----------|---------------|
| Built or automated something (a script, a pipeline, a tool setup) | `docs/automation/project-placeholder.md` |
| Did GRC analysis or documentation (a risk assessment, a control mapping, a vendor review, a policy) | `docs/automation/project-analysis-template.md` |

Each template has a filled-out example. Read the example first, then write yours.

| Template | Its example |
|----------|-------------|
| `project-placeholder.md` (built something) | `example-access-review-automation.md` |
| `project-analysis-template.md` (analyzed something) | `example-vendor-risk-analysis.md` |

**Rename it in the menu.** The menu at the top of your site still says "Your Project 01 - Built something" or "Your Project 02 - Analyzed something" until you change it. Open `mkdocs.yml`, find the `nav:` section, and change the words before the colon to your project's name. Leave the file name after the colon alone. Then update the matching card on `docs/index.md` (see **Add more projects** below for what a card looks like).

**Delete a template you are not using.** Same three steps as deleting an example (below).

**Do not publish the examples as your own work.** They are there to show you the shape of a good write-up. Delete them before you share your link.

### Delete the examples
Each page lives in three places. Remove it from all three, or your site will have broken links.

1. **The file.** Open it in `docs/automation/`, click the **⋯** menu at the top right of the file, choose **Delete file**, then **Commit changes**.
2. **Its card on the home page.** Open `docs/index.md`, click the pencil, and delete that page's whole card: everything from `<a class="project-card"` down to and including the next `</a>`. Commit.
3. **Its menu line.** Open `mkdocs.yml`, click the pencil, and delete that page's line under `nav:`. Commit.

**Do not have a project yet?** Work through a hands-on practice project, then write it up here using the analysis template. If you do this, say clearly that it was a practice project with fictional data. Hiring managers respect honesty and are quick to spot anything inflated.

### Before you publish anything, check:
- [ ] No passwords, keys, tokens, or account numbers
- [ ] No real company, employee or customer names unless you have permission
- [ ] Screenshots and logs have sensitive details blacked out
- [ ] You can explain every sentence in an interview
- [ ] If it was a practice project with fictional data, you say so

---

## Optional extras

### Remove the templates page
The `Templates` page has three fill-in-the-blank documents (policy, risk assessment, control mapping). Do not want it? Delete `docs/templates.md`, then delete the line `- Templates: templates.md` from `mkdocs.yml`.

### Add more projects
1. **Make the page.** Open a template, select all the text and copy it. Then go to `docs/automation/`, choose **Add file → Create new file**, give it a short name ending in `.md` (for example `vendor-review.md`), paste, and commit.
2. **Add a card** on `docs/index.md`. Copy one existing card, from `<a class="project-card"` down to and including `</a>`, and paste it right below. Then change three things:
   - the link: `href="automation/vendor-review/"` (your file name, **without** `.md`, ending in `/`)
   - the title between `<h3>` and `</h3>`
   - the one-line description between `<p>` and `</p>`
3. **Add a menu line** under `nav:` in `mkdocs.yml`, lined up with the other project lines:
   `      - Vendor Review: automation/vendor-review.md`

### Preview on your own computer (advanced, skip at first)
```bash
pip install -r requirements.txt
mkdocs serve
```
Then open `http://127.0.0.1:8000`.

---

## Something went wrong?

| What you see | What to do |
|--------------|------------|
| **Red X in the Actions tab** | Click the run, then click the red step to read the error. The most common cause is a typo in `mkdocs.yml`. Spaces matter in that file. Compare it with the original. |
| **The Action says "permission denied" or "403"** | Go to **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, click **Save**, then click **Re-run all jobs** on the failed run. |
| **There is no `gh-pages` branch** | The Action has not run successfully yet. Fix the Actions tab first. |
| **My site shows a 404 page** | Check **Settings → Pages** is set to the `gh-pages` branch and `/ (root)`. Wait a few minutes, then hard-refresh. |
| **The site has no styling or looks broken** | `site_url` in `mkdocs.yml` is probably wrong. It must match your real address from Step 4, including the repo name. |
| **I do not see the Actions tab, or no run appears** | The `.github` folder did not upload. See the **Check this** note in Step 2. |
| **My change is not showing** | Wait 2 minutes and hard-refresh (**Ctrl + Shift + R**, or **Cmd + Shift + R** on a Mac). Then check the Actions tab for a green check. |

Still stuck? Email hello@buildingingrc.com and say which step you are on and what you see.

---

## Git on your own computer (optional, later)

You do not need this to finish setup. Learn it when you are ready to work faster.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git   # copy your repo to your computer
cd YOUR-REPO-NAME
git status                       # what has changed?
git add .                        # get your changes ready to save
git commit -m "Add first project"   # save them, with a note
git push                         # send them to GitHub (this updates your site)
git log --oneline                # see your save history
```

Write commit notes like a note to future-you: "Add access review project", not "stuff".

## Keeping secrets out of your repo

The `.gitignore` already blocks `.aws/credentials`, `.env` files, Terraform state, `venv/`, `__pycache__/` and common build junk. If you add a new tool that creates local secrets or cache files, add its pattern to `.gitignore` **before** your first commit that involves it, not after. Anything you push to a public repo is public.
