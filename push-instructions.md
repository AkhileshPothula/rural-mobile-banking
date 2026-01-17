# Push to GitHub

1. Create a new repository on GitHub:
   - Go to https://github.com/new
   - Repository name: `rural-mobile-banking` (or your choice)
   - Keep it Public or Private as you prefer
   - Do NOT initialize with README (you already have one)

2. Add remote and push (run these commands in the project folder):

```powershell
# Replace YOUR_USERNAME with your GitHub username
git remote add origin https://github.com/YOUR_USERNAME/rural-mobile-banking.git
git branch -M main
git push -u origin main
```

3. After push, your repo will be at:
   https://github.com/YOUR_USERNAME/rural-mobile-banking

Notes:
- Ensure you’re authenticated (GitHub CLI, Personal Access Token, or SSH key).
- If you use a token, use it as the password when prompted.
