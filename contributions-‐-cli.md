```markdown
# Developer CLI Instructions

## Step 1: Update the Develop Branch
Run the following commands to ensure your local develop branch is up to date:
```bash
git checkout develop
git pull origin develop
```

## Step 2: Create a New Feature Branch
Create and switch to a new feature branch (use a descriptive name):
```bash
git checkout -b feature/your-feature-name
```

## Step 3: Develop Your Feature
Work on your feature and commit your changes incrementally:
```bash
git add .
git commit -m "Add new feature: brief description of changes"
```

## Step 4: Push Your Feature Branch to GitHub
Push your new branch to the remote repository:
```bash
git push -u origin feature/your-feature-name
```

## Step 5: Create a Pull Request (PR)
Option 1: Using the GitHub CLI (if installed):
```bash
gh pr create --base develop --head feature/your-feature-name --title "Feature: your feature name" --body "Description of the feature and related changes."
```
Option 2: Open your repository in your browser to create the PR manually.
```
```
