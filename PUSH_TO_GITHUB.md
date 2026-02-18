# How to Push to GitHub

Follow these steps to push the GraphQL documentation to your repository.

---

## Files Created

1. `GRAPHQL_QUERIES_REFERENCE.md` - Complete GraphQL queries reference
2. `SPRING_BOOT_ANNOTATIONS.md` - Spring Boot GraphQL annotations guide
3. `PUSH_TO_GITHUB.md` - This file

---

## Prerequisites

Make sure you have:
- Git installed
- GitHub account configured
- Repository created: https://github.com/manikumar-kathi-ca/graphql.git

---

## Step-by-Step Instructions

### 1. Copy files to your local directory

Copy all `.md` files from `/home/claude/graphql-docs/` to your local machine.

---

### 2. Initialize Git (if not already done)

```bash
cd /path/to/your/graphql/folder
git init
```

---

### 3. Configure Git (if first time)

```bash
git config --global user.name "Mani Kumar Kathi"
git config --global user.email "manikumar.kathi.ca@gmail.com"
```

---

### 4. Add remote repository

```bash
git remote add origin https://github.com/manikumar-kathi-ca/graphql.git
```

---

### 5. Add files to staging

```bash
# Add all markdown files
git add *.md

# Or add specific files
git add GRAPHQL_QUERIES_REFERENCE.md
git add SPRING_BOOT_ANNOTATIONS.md
git add PUSH_TO_GITHUB.md

# Or add everything
git add .
```

---

### 6. Check status

```bash
git status
```

You should see:
```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   GRAPHQL_QUERIES_REFERENCE.md
        new file:   SPRING_BOOT_ANNOTATIONS.md
        new file:   PUSH_TO_GITHUB.md
```

---

### 7. Commit changes

```bash
git commit -m "Add comprehensive GraphQL documentation with ASCII tables"
```

---

### 8. Push to GitHub

```bash
# First time push
git push -u origin main

# If branch is master instead of main
git push -u origin master
```

---

### 9. If repository already has content

If the repository already has a README or other files:

```bash
# Pull first to merge
git pull origin main --allow-unrelated-histories

# Then push
git push origin main
```

---

## Alternative: Using GitHub Desktop

### 1. Open GitHub Desktop

### 2. Add Local Repository
- File → Add Local Repository
- Select your folder with the `.md` files

### 3. Review Changes
- You'll see all files in the left panel

### 4. Commit
- Add commit message: "Add GraphQL documentation"
- Click "Commit to main"

### 5. Push
- Click "Push origin" button at top

---

## Alternative: Using GitHub Web Interface

### 1. Go to your repository
https://github.com/manikumar-kathi-ca/graphql

### 2. Click "Add file" → "Upload files"

### 3. Drag and drop the .md files

### 4. Add commit message
"Add comprehensive GraphQL documentation"

### 5. Click "Commit changes"

---

## Verify Upload

After pushing, visit:
https://github.com/manikumar-kathi-ca/graphql

You should see:
- GRAPHQL_QUERIES_REFERENCE.md
- SPRING_BOOT_ANNOTATIONS.md
- PUSH_TO_GITHUB.md

---

## Create README.md (Optional)

Create a `README.md` in the root:

```markdown
# GraphQL Reference Documentation

Comprehensive GraphQL query reference and Spring Boot integration guide.

## Contents

- [GraphQL Queries Reference](GRAPHQL_QUERIES_REFERENCE.md) - Complete query syntax guide
- [Spring Boot Annotations](SPRING_BOOT_ANNOTATIONS.md) - Spring GraphQL annotations

## Quick Start

### Basic Query Example
\`\`\`graphql
query {
  users {
    id
    name
    email
  }
}
\`\`\`

### Spring Boot Example
\`\`\`java
@Controller
public class UserController {
    @QueryMapping
    public List<User> users() {
        return userRepository.findAll();
    }
}
\`\`\`

## Resources

- GraphQL Official: https://graphql.org/
- Spring GraphQL: https://spring.io/projects/spring-graphql

## Author

Mani Kumar Kathi
```

Then push:
```bash
git add README.md
git commit -m "Add README"
git push origin main
```

---

## Troubleshooting

### Authentication Error

If you get authentication error:

**Option 1: Use Personal Access Token**
1. Go to GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Use token as password when pushing

**Option 2: Use SSH**
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "manikumar.kathi.ca@gmail.com"

# Add to GitHub
cat ~/.ssh/id_ed25519.pub
# Copy output and add to GitHub → Settings → SSH Keys

# Change remote to SSH
git remote set-url origin git@github.com:manikumar-kathi-ca/graphql.git
```

---

### Branch Name Mismatch

If error says branch doesn't exist:

```bash
# Check current branch
git branch

# Rename to main
git branch -M main

# Push
git push -u origin main
```

---

### Repository Not Empty

If repository has existing content:

```bash
# Pull and merge
git pull origin main --rebase

# Then push
git push origin main
```

---

## One-Line Commands (Quick Reference)

```bash
# Clone, add, commit, push
git clone https://github.com/manikumar-kathi-ca/graphql.git
cd graphql
cp /path/to/*.md .
git add .
git commit -m "Add GraphQL documentation"
git push origin main
```

---

## File Locations

Files are located at:
```
/home/claude/graphql-docs/
├── GRAPHQL_QUERIES_REFERENCE.md
├── SPRING_BOOT_ANNOTATIONS.md
└── PUSH_TO_GITHUB.md
```

Copy these to your local machine and push to GitHub.

---

**Need Help?**

If you encounter issues:
1. Check Git status: `git status`
2. Check remote: `git remote -v`
3. Check branch: `git branch`
4. Check logs: `git log --oneline`

---

**Repository:** https://github.com/manikumar-kathi-ca/graphql  
**Created:** February 2026
