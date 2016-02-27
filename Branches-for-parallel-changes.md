# Branches

Procedure for creating a new branch to house experimental work

1. Use `Team > Switch To > New Branch`
1. Enter a descriptive name for the branch (ex: FlapWithPID)
1. Make at least one change to the source code
1. Use `Team > Commit` to commit the change locally
1. Use `Team > Push to Upstream` to create the remote branch target

Working with a branch for the first time

1. Use `Team > Pull` to obtain the new branch name
1. Use `Team > Switch To > Other`
1. Pick origin/_branch-name_ under Remote Tracking
1. Press the `Checkout` button
1. Press the `Checkout as New Local Branch` button
1. Leave the defaults and press the `Finish` button

Working with an established branch

1. Use `Team > Switch To > _branch-name_`
1. Use  Team > Pull to get the latest code
1. Make any changes needed
1. Use `Team > Commit`
1. Use `Team > Push to Upstream`

Merging changes from main line code (Master branch)

1. Use `Team > Switch To > _branch-name_`
1. Use `Team > Merge` to merge "origin/master" branch into _branch-name_
1. Note that this is merging "master" into your branch, not the other way around

Merging changes back into main line code

1. After testing is completed and you want to make the changes part of the main project
1. Commit and push any final branch changes
1. Switch to the master
1. Pull to get latest code for "master"
1. Merge "origin/_branch-name_" into "master" (opposite direction from above)
1. Commit and push

