# Git Assessment - My list of commands used
# Step 1 - Navigate terminal, set up directory
```
pwd
mkdir Projects
cd Projects
mkdir cmd_line_git_challenge
cd cmd_line_git_challenge
```
# Step 2 - Check for hidden files
```
ls -a
```
# Step 3 - Create .gitignore with text
```
echo "**/.DS_Store" > .gitignore
```
# Step 4 - Check it was created
```
ls -a
cat .gitignore
```
# Step 5 - Initialise git repo#
```
git init
```
# Step 6 - Check status
```
git status
```
# Step 7 - Stage and commit everything
```
git add .
git commit -m "Initial commit"
```
# Step 8 - Check status
```
git status
```
# Step 9 - Print commit history
```
git log
```
# Step 10 - Connect to GitHub (paste your URL)
```
git remote add origin <https://github.com/dal3ks/cmd_line_git_challenge.git>
```
# Step 11 - Push to GitHub
```
git push -u origin main
```
# Step 12 - Create README
```
echo "# Command Line & Git Challenge\n\nThis is my challenge repo" > README.md
```
# Step 13 - Check status
```
git status
```
# Step 14 - Create lib and spec directories
```
mkdir lib
cd lib
echo "# Your code goes here" > code.rb
cd ..
mkdir spec
cd spec
echo "# Your tests go here" > code_spec.rb
cd ..
```
# Step 15 - Check status
```
git status
```
# Step 16 - Commit README first
```
git add README.md
git commit -m "Adds README"
```
# Step 17 - Commit everything else
```
git add .
git commit -m "Adds code and test file structure"
```
# Step 18 - Last push
```
git push
```
