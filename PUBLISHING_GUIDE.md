# Step-by-Step: Publish SF Metadata Parser to GitHub

## Prerequisites

Before you start, make sure you have:

- [ ] A **GitHub account** (free at github.com)
- [ ] **Git** installed on your machine (`git --version` to check)
- [ ] **GitHub CLI** (optional but recommended — `brew install gh` on Mac, or download from cli.github.com)

---

## Step 1: Download the Repository Files from Claude

Download the complete `sf-metadata-parser/` folder that Claude created. It contains:

```
sf-metadata-parser/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── sf-metadata-parser/
│       └── SKILL.md
├── examples/
│   └── sample-usage.md
├── README.md
├── LICENSE
└── .gitignore
```

Save this folder somewhere on your local machine, e.g., `~/projects/sf-metadata-parser/`.

---

## Step 2: Personalize the Files

Open these files and replace placeholders with your actual info:

### In `.claude-plugin/plugin.json`:
```
"name": "YOUR_NAME"        →  "name": "John Doe"
"email": "YOUR_EMAIL..."   →  "email": "john@example.com"
```

### In `.claude-plugin/marketplace.json`:
```
Same — replace YOUR_NAME and YOUR_EMAIL
```

### In `LICENSE`:
```
Copyright (c) 2026 YOUR_NAME  →  Copyright (c) 2026 John Doe
```

### In `README.md`:
```
YOUR_GITHUB_USERNAME  →  johndoe  (your actual GitHub username)
```

---

## Step 3: Create the GitHub Repository

### Option A: Using GitHub CLI (Fastest)

```bash
# Navigate to your project folder
cd ~/projects/sf-metadata-parser

# Login to GitHub (one-time)
gh auth login

# Create the repo and push in one command
git init
git add .
git commit -m "Initial release: SF Metadata Parser skill v1.0.0"
gh repo create sf-metadata-parser --public --source=. --push --description "Claude Code plugin to parse SAP SuccessFactors OData metadata into Excel data dictionaries, Word reports, and CSV exports"
```

Done! Your repo is live. Skip to Step 6.

### Option B: Using GitHub Web + Git CLI

#### 3a. Create the repo on GitHub

1. Go to **github.com/new**
2. Fill in:
   - **Repository name**: `sf-metadata-parser`
   - **Description**: `Claude Code plugin to parse SAP SuccessFactors OData metadata into Excel data dictionaries, Word reports, and CSV exports`
   - **Visibility**: Public
   - **Do NOT** initialize with README, .gitignore, or license (we already have these)
3. Click **Create repository**
4. GitHub will show you a Quick Setup page — keep this open

#### 3b. Push your local files

```bash
# Navigate to your project folder
cd ~/projects/sf-metadata-parser

# Initialize git
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial release: SF Metadata Parser skill v1.0.0"

# Set the main branch
git branch -M main

# Connect to your GitHub repo (copy the URL from the Quick Setup page)
git remote add origin https://github.com/YOUR_USERNAME/sf-metadata-parser.git

# Push
git push -u origin main
```

---

## Step 4: Add GitHub Topics (Improves Discoverability)

1. Go to your repo page: `github.com/YOUR_USERNAME/sf-metadata-parser`
2. Click the **⚙️ gear icon** next to "About" (top right of repo)
3. Add these **Topics**:
   ```
   claude-code
   claude-skill
   agent-skill
   sap
   successfactors
   odata
   metadata
   data-dictionary
   hr-tech
   employee-central
   claude-plugin
   ```
4. Add a **Website** URL if you have one
5. Click **Save changes**

---

## Step 5: Create a Release (Recommended)

Releases make your plugin versioned and professional:

### Using GitHub CLI:
```bash
gh release create v1.0.0 --title "v1.0.0 — Initial Release" --notes "## SF Metadata Parser v1.0.0

First public release of the SAP SuccessFactors OData Metadata Parser skill for Claude.

### Features
- Parse \$metadata XML into multi-sheet Excel data dictionaries
- Generate Word document reports with TOC and entity details
- Export flat CSV for integration mapping
- Compare metadata between two SF instances
- Auto-categorize entities by SF module
- Color-coded formatting (key fields, required, custom, read-only)
- Navigation property and association mapping

### Supported Entities
- Employee Central (User, EmpJob, EmpEmployment, etc.)
- Recruiting (JobRequisition, JobApplication, Candidate)
- Performance & Goals (FormTemplate, Goal_*)
- Time Management (EmployeeTime, TimeAccount)
- Foundation Objects (FOCompany, FODepartment, etc.)
- Custom MDF objects (cust_*)
"
```

### Using GitHub Web:
1. Go to your repo → **Releases** (right sidebar) → **Create a new release**
2. Tag: `v1.0.0`
3. Title: `v1.0.0 — Initial Release`
4. Write release notes (copy from above)
5. Click **Publish release**

---

## Step 6: Submit to Official Anthropic Plugin Directory

1. Go to **platform.claude.com/plugins/submit**
   (or use the in-app form in Claude Code)
2. Fill in:
   - **Plugin name**: sf-metadata-parser
   - **GitHub URL**: `https://github.com/YOUR_USERNAME/sf-metadata-parser`
   - **Description**: Parse SAP SuccessFactors OData $metadata into Excel, Word, CSV
   - **Category**: Enterprise
3. Submit and wait for Anthropic's review

---

## Step 7: Verify Installation Works

Test that others can install your plugin:

### In Claude Code:
```bash
# Install from your GitHub repo
/plugin install YOUR_USERNAME/sf-metadata-parser

# Verify it loaded
/plugin list
```

### In Claude.ai:
1. Go to **Settings → Skills**
2. Upload the `SKILL.md` file
3. Start a conversation and upload a `$metadata` XML file
4. Ask: "Parse this SuccessFactors metadata into an Excel data dictionary"

---

## Step 8: Promote Your Skill

### Automatic Indexing
These community sites will auto-discover your skill from GitHub:
- **skillhub.club** — Auto-indexes public repos with SKILL.md files
- **skillsmp.com** — Scrapes GitHub regularly for agent skills

### Manual Promotion
- **SAP Community** (community.sap.com) — Write a blog post showing the tool in action
- **LinkedIn** — Post with hashtags: #SAP #SuccessFactors #AI #Claude #HRTech
- **Reddit** — r/SAP, r/ClaudeAI, r/anthropic
- **X/Twitter** — Tag @AnthropicAI and use #AgentSkills

---

## Ongoing Maintenance

### Updating Your Skill

```bash
# Make changes to SKILL.md or other files
# Then:
git add .
git commit -m "v1.1.0: Added support for Workforce Analytics entities"
git push

# Create a new release
gh release create v1.1.0 --title "v1.1.0" --notes "Added Workforce Analytics entity support"
```

### Bump the version in `plugin.json`:
```json
"version": "1.1.0"
```

Users who installed via marketplace will get updates automatically.

---

## Quick Reference — All Commands

```bash
# One-time setup
cd ~/projects/sf-metadata-parser
git init
git add .
git commit -m "Initial release: SF Metadata Parser skill v1.0.0"
gh repo create sf-metadata-parser --public --source=. --push
gh release create v1.0.0 --title "v1.0.0"

# Submit to Anthropic
# → platform.claude.com/plugins/submit

# Test installation
# In Claude Code: /plugin install YOUR_USERNAME/sf-metadata-parser
```

That's it! Your skill is live. 🚀
