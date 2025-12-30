# GitHub Pages Deployment Steps

## Important: Repository Name Requirement

For your site to be available at `https://medhansh-sharma.github.io/`, you **must** create a repository named exactly:
```
medhansh-sharma.github.io
```
(This must match your GitHub username exactly)

## Step-by-Step Instructions

### Option A: Create New Repository for User Site (Recommended)

1. **Create the Repository on GitHub**
   - Go to https://github.com/medhansh-sharma (or log into that account)
   - Click the "+" icon → "New repository"
   - Repository name: `medhansh-sharma.github.io` (must be exact, including hyphens)
   - Set it as Public (required for free GitHub Pages)
   - **Do NOT** initialize with README, .gitignore, or license
   - Click "Create repository"

2. **Update Your Local Git Remote**
   ```bash
   git remote remove origin
   git remote add origin https://github.com/medhansh-sharma/medhansh-sharma.github.io.git
   ```

3. **Push Your Code**
   ```bash
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to your repository: https://github.com/medhansh-sharma/medhansh-sharma.github.io
   - Click **Settings** tab
   - Scroll down to **Pages** in the left sidebar
   - Under **Source**, select **GitHub Actions** (NOT "Deploy from a branch")
   - The page will save automatically

5. **Wait for Deployment**
   - Go to the **Actions** tab in your repository
   - You should see a workflow run starting
   - Wait for it to complete (usually 1-2 minutes)
   - Once complete, your site will be live at: `https://medhansh-sharma.github.io/`

---

### Option B: Use Existing `blogs` Repository (Alternative)

If you want to keep using the `blogs` repository, your site will be at:
```
https://medhansh-sharma.github.io/blogs/
```

In this case:
1. Update `baseURL` in `hugo.yaml` to: `https://medhansh-sharma.github.io/blogs/`
2. Push your code: `git push origin main`
3. Go to repository Settings → Pages
4. Select **GitHub Actions** as the source
5. Site will be available at: `https://medhansh-sharma.github.io/blogs/`

---

## Verifying Deployment

1. **Check GitHub Actions**
   - Go to the **Actions** tab in your repository
   - You should see workflow runs with green checkmarks when successful

2. **Check GitHub Pages Settings**
   - Go to Settings → Pages
   - You should see: "Your site is live at https://medhansh-sharma.github.io/"

3. **Visit Your Site**
   - Wait a few minutes after deployment completes
   - Visit: `https://medhansh-sharma.github.io/`
   - Your Hugo site should be live!

## Troubleshooting

- **If Actions fail**: Check the Actions tab for error messages
- **If site doesn't load**: Wait 5-10 minutes, GitHub Pages can take time to propagate
- **If styles are missing**: Verify `baseURL` in `hugo.yaml` matches your actual URL
- **For user site**: Repository name MUST be `username.github.io` exactly

