 git config --global user.email "aaravbhatta555@gmail.com"
  git config --global user.name "Aarav"

echo "# ManagementSystem" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/aaravbhatta555-a11y/ManagementSystem.git
git push -u origin main