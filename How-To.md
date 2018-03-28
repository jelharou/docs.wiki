# Github
* [[Move Github Wiki To Different Repository]]
# Move Github Wiki To Different Repository
1. Create new repository with wiki and initial page if not already created
2. `git clone <old-repository>.wiki.git`
3. `cd <local-directory>`
4. `git remote rm origin`
5. `git remote add origin <new-repository>.wiki.git`
6. `git push -f origin master`