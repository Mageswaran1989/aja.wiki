### Myself:
Git is such an easy tool to use, you know? no matter what I do I always need to refer these commands once in a while...
- `git clone https://github.com/Mageswaran1989/aja`
- `git checkout -b new_branch_name`
- `git add <files>`
- `git commit -m "<message>"`
- `git push origin HEAD`
- `git checkout -b develop origin/develop`
- `git rebase origin/master` to update develop branch to the latest master branch
- `git pull origin` to update local master with git repo master
- `git rebase --interactive HEAD~N` where `N` is number of previous commits to merge into single commit,  
   leave the top commit message and change other `pick` tag to `s` and save the changes  
- `git log` to see your changes and logs  
- `git config --global credential.helper 'cache --timeout 3600'`  to cache user credentials  

### Contributers:
Go to your https://github.com/ account and fork Aja into your account
- `git clone https://github.com/<YOURNAME>/aja`
- `git remote add upstream https://github.com/Mageswaran1989/aja.git` to add & track mainline Aja changes
- `git remote show origin`
- `git fetch upstream` to update your copy of upstream
- `git checkout -b new_branch_name upstream/master` to create a branch with respect to upstream/master branch
- `git checkout -b new_branch_name upstream/develop` to create a branch with respect to upstream/develop branch
- `git add <files>`
- `git commit -m "<message>"`
- `git push origin HEAD`
- `git show` to check your changes that are commited
- `git log` to see committed messages