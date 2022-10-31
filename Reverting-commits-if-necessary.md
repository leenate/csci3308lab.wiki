`git reset *commit code* (commit code example 00a00aaaa) `

`git reset --soft HEAD@{1}`

`git commit -m "text"`

`git push `

Note - Does not actually remove a commit, instead creates a new commit that reverses all the changes. Deleting a commit once pushed to remote is not possible. 