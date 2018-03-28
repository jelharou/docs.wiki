0. Create new repository with wiki and initial page, if not already created
1. `git clone <old-repository>.wiki.git`
2. `cd <local-directory>`
3. `git remote rm origin`
4. `git remote add origin <new-repository>.wiki.git`
5. `git push -f origin master`
6. Optionally disable old wiki