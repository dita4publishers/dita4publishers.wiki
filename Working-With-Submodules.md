The DITA For Publishers master project uses submodules for each of the individual toolkit plugins.

This adds a little complexity to managing your local git repository.

When you clone the repo you'll check out the .gitmodules configuration file and 

The submodules are not automatically updated when you update the main project: they are set at a specific commit.

To update the submodules to the latest versions, use the command:

`git submodule update --remote --merge`

Each submodule is a separate git repository, so you can work in the submodule directory as long as you're careful.

When the module is first updated it will be on a disconnected HEAD (no associated branch). 

Before you start working, checkout the appropriate branch (e.g., master), do your work, commit it **and push it** to the remote repository.

Then do the submodule update --remote --merge command to make the master project refer to this latest commit.

Once you do that, you can push the changes to the master project to the remote repository.

Also, be careful when switching branches: you must re-update the submodules on the branch it's versions of the submodules are older than the branch you're switching from.

See <http://stackoverflow.com/questions/5828324/update-git-submodule> for some submodule tips.