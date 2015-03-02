To Create a Branch

1. Create a new branch for your game feature to-be-developed off of the develop branch codebase:
 `git checkout -b myNewFeature develop`

To Use Your Branch

2. Write your code.
3. Add the modified files to git:
`git add [file\path\name\here]`
4. `git commit -m"Explanation of your code."`
5. Push everything up to your feature branch's remote repo on GitHub:
 `git push origin`
6. Switch back to your develop branch:
 `git checkout develop`
7. Pull to make sure you're merging into the most recent version of the codebase.
8. Merge your branch back into develop:
 `git merge --no-ff myNewFeature`
9. Push everything up to the develop branch's remote repo on GitHub:
 `git push origin`