# What is GitHub?

GitHub is a web-based platform for version control and collaboration. It uses Git to track changes in code, allowing developers to work together on projects, maintain code history, and manage different versions of their work.

## Key Features
- **Version Control**: Track all changes made to your code
- **Collaboration**: Work with multiple developers on the same project
- **Repositories**: Store your project files and history
- **Branching**: Create separate development paths
- **Pull Requests**: Propose and review code changes

---

# How to Upload Data on GitHub

## Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com)
2. Sign up with your email, create a username, and password
3. Verify your email address

## Step 2: Create a New Repository
1. Log in to your GitHub account
2. Click the **+** icon in the top right corner
3. Select **New repository**
4. Enter a repository name
5. Add a description (optional)
6. Choose **Public** or **Private**
7. Optionally add a README file
8. Click **Create repository**

## Step 3: Install Git
1. Download Git from [git-scm.com](https://git-scm.com)
2. Install it on your computer
3. Configure Git:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

## Step 4: Clone the Repository (or Initialize Locally)
**Option A - Clone existing repository:**
```bash
git clone https://github.com/username/repository-name.git
cd repository-name
```

**Option B - Initialize local folder:**
```bash
cd your-local-folder
git init
git remote add origin https://github.com/username/repository-name.git
```

## Step 5: Add Your Data/Files
1. Copy your files into the repository folder
2. Check the status:
   ```bash
   git status
   ```

## Step 6: Stage Your Changes
```bash
git add .
```
(This adds all files, or use `git add filename.txt` for specific files)

## Step 7: Commit Your Changes
```bash
git commit -m "Initial commit" -m "Description of your changes"
```

## Step 8: Push to GitHub
```bash
git push -u origin main
```
(Use `git push origin main` for subsequent pushes)

## Step 9: Verify on GitHub
1. Go to your repository on GitHub
2. Refresh the page
3. Your files should now appear in the repository

---

## Alternative: Using GitHub Desktop (GUI)
1. Download [GitHub Desktop](https://desktop.github.com)
2. Sign in with your GitHub account
3. Clone your repository
4. Add files to the folder
5. Commit changes with a message
6. Click **Push** to upload to GitHub 
