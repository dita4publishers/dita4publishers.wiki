The DITA For Publishers master project uses submodules for each of the individual toolkit plugins.

This adds a little complexity to managing your local git repository.

The easiest way to get this repository and all of the submodules is to clone this repository using git's --recursive flag:

`git clone https://github.com/dita4publishers/dita4publishers --recursive`

If you choose not to use the `--recursive` option, the repo you'll check out has the .gitmodules configuration file in the root directory. The directories for the submodules will be created (e.g., toolkit_plugins/org.dita-community.common.xslt/ exists) but the files won't be there.

To populate the submodules, run these two commands:

`git submodule init`

`git submodule update`

That will set up the submodules and pull the files from their respective repositories. 

Note that when you first populate the submodules, they are checked out to a specific commit, which means they're not on any branch. If you want to make changes to the files in the submodule, you must check out or create a branch first, so that you can manage your commits properly:

`git checkout -b $branch-name`

The submodules are not automatically updated when you update the main project: they are set to a specific commit.

To update the submodules to the latest versions, use the command:

`git submodule update --remote --merge`

Each submodule is a separate git repository, so you can work in the submodule directory as long as you're careful.

Before you start working, checkout the appropriate branch (e.g., master), do your work, commit it **and push it to the remote repository**.

Then do the submodule update --remote --merge command to make the master project refer to this latest commit.

Once you do that, you can push the changes to the master project to the remote repository.

Also, be careful when switching branches: you must re-update the submodules on the branch if its versions of the submodules are older than the branch you're switching from.

See <http://stackoverflow.com/questions/5828324/update-git-submodule> for some submodule tips.

To work on a branch that doesn't include the submodules, such as the gh-pages branch for the the dita4publishers project, create a new clone to work in and specify the branch with the -b parameter of the git clone command:

`git clone -b gh-pages http://...`

### Removing or Changing the Repo For a Submodule

If you want to remove a submodule completely or replace the current remote repo with a new one, you must run a few commands to get rid the original module.

See this StackOverflow entry: <http://stackoverflow.com/questions/1260748/how-do-i-remove-a-git-submodule>

Here is the net:

Remove config entries:

    git config -f .git/config --remove-section submodule.$submodulepath
    git config -f .gitmodules --remove-section submodule.$submodulepath
 
Remove directory from index:

    git rm --cached $submodulepath
    Commit

Delete unused files:

    rm -rf $submodulepath
    rm -rf .git/modules/$submodulepath

### Applying Commands to All Submodules

You use the "git submodule foreach" command to apply git commands to all the submodules in your repository:

    git submodule foreach git status

Will run "git status" against each submodule.

To check out each submodule to the "master" branch, you would do

    git submodule foreach git checkout master

Likewise, to push all committed submodules you would do:

    git submodule foreach git push origin master

On OSX or Linux within a bash shell or on Windows using the git command window, you can apply shell commands and processing using this basic format

    cd toolkit_plugins
    for i in *;do {some command} $i;done

In the for loop the variable $i will be equal to the name of each directory under toolkit_plugins.