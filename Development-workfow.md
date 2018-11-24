## Development workflow

We have two branches:
1) master (stable version. We will deploy only from this branch)
2) dev (development branch)

When you start working on a feature, build on top of the dev branch.

`git checkout dev`

Now create a branch where you'll be working on from the dev branch (this will be a copy of the dev branch until you add commits to it).

`git checkout -b my_branch`

When you're done and want to open a pull request, push your branch to this repository.

`git push origin my_branch`

When you visit the [repository](https://github.com/AlexandruGhergut/find-me-a-buddy) again, Github should give you the option of opening a pull request against the dev branch.

Merge your feature when you get approval from 1 or 2 team members. Don't forget to delete your branch from the remote repository.