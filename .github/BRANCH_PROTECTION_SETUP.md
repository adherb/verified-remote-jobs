# Branch Protection Setup Guide

Since this repository is at `https://github.com/adherb/verified-remote-jobs`, follow these steps to protect the main branch:

## Setup Instructions

### 1. Push Your Changes First
```bash
git add .
git commit -m "Initial commit: Add verified remote companies list and contribution guidelines"
git push -u origin main
```

### 2. Enable Branch Protection Rules

1. Go to: https://github.com/adherb/verified-remote-jobs/settings/branches
2. Click **"Add rule"** or **"Add branch protection rule"**
3. In **"Branch name pattern"**, enter: `main`

### 3. Recommended Protection Settings

Check these options:

#### **Require a pull request before merging**
- ✅ Enable this
- ✅ **Require approvals**: Set to 1 (you'll approve PRs)
- ✅ **Dismiss stale pull request approvals**: Optional but recommended

#### **Require status checks to pass**
- Optional for now (you can add this later if you set up CI/CD)

#### **Require conversation resolution before merging**
- ✅ Enable this (ensures all PR comments are addressed)

#### **Require signed commits**
- Optional (adds extra security but not critical for this project)

#### **Require linear history**
- ✅ Enable this (keeps git history clean)

#### **Do not allow bypassing the above settings**
- ⚠️ **Leave unchecked** (so you as admin can still push directly if needed for urgent fixes)

#### **Rules applied to everyone**
- ✅ **Include administrators**: Check this if you want to force yourself to use PRs too (recommended for discipline)

### 4. Save Changes

Click **"Create"** or **"Save changes"** at the bottom.

## What This Achieves

✅ **Contributors must use Pull Requests** - No direct commits to main
✅ **You review all changes** - Quality control maintained
✅ **Clean git history** - Linear, easy to follow
✅ **Professional workflow** - Standard open-source practices

## Alternative: Use GitHub CLI (If Installed)

If you install GitHub CLI (`brew install gh` on macOS), you can set this up with:

```bash
gh repo set-default adherb/verified-remote-jobs

gh api repos/adherb/verified-remote-jobs/branches/main/protection \
  --method PUT \
  --field required_pull_request_reviews[required_approving_review_count]=1 \
  --field required_pull_request_reviews[dismiss_stale_reviews]=true \
  --field required_conversation_resolution=true \
  --field required_linear_history=true \
  --field enforce_admins=false
```

---

**Note:** You'll need to push your commits to GitHub before you can set up branch protection rules.
