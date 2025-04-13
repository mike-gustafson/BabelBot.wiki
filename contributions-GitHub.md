# GitHub Website Instructions

## Step 1: Navigate to the Repository
Log in to GitHub and open your repository page.

## Step 2: Create a New Branch
- Click the branch dropdown (it typically shows "develop" by default).
- Type your new branch name (e.g., `Mike/create-account-CRUD-routes`) in the search box.
- Click **"Create branch: name/your-feature-name"**.
- All branches should be names "username/action-'feature-name'" to make code review simple
  - examples:
    mike/create-account-CRUD-routes
    francine/edit-homepage
    howard/remove-error-modal
- No branch should edit multiple features at once
  - adding a page should be a single pull request so creating an account editing form and a navbar would be two requests like: "mike/create-account-edit-form" and "mike/create-navbar", not one branch with both edits
  - No two branches should be working on the same feature at the same time

## Step 3: Edit Code and Commit Changes
- Open your project folder in VSCode.
- Make your changes locally using VSCode.
- Open your terminal and navigate to your project directory.
- Stage and push your changes with:
  ```bash
  git add .
  git commit -m "descriptive message"
  git push

## Step 4: Submit a Pull Request (PR)
- Click on the **"Pull requests"** tab in your repository.
- Click the green **"New pull request"** button.
- Ensure the base branch is set to **develop** and the compare branch is your feature branch.
- Review the changes, add a title and description, then click **"Create pull request"**.
```
