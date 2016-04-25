This is the master project for DITA for Publishers project. It contains materials that apply to the project as a whole, with references to submodules managed as separate repositories, either here in the dita4publishers organization or elsewhere, such as the DITA Community organization or other projects.

### The Plugins are Git Submodules

Note that each plugin is a separate git repository, defined as submodules to the main dita4publisher project (this project). The easiest way to get this repository and all of the submodules is to clone this repository using git's `--recursive` flag: 

    git clone https://github.com/dita4publishers/dita4publishers --recursive

Or you can selectively use individual plugins in your environment.
The general process for making git submodules is here: <http://stackoverflow.com/questions/359424/detach-subdirectory-into-separate-git-repository/17864475#17864475>

See the project Web site for complete documentation <http://www.dita4publishers.org/dita4publishers>

See [[Working With Submodules]] if you need to work with the project source code.

NOTE: As of 21 Sept I am still working on getting proper release packaging in place for use with GitHub. Note that if you download the Zip of this project you will *NOT* get the plugins. The easiest thing to do is to locally clone the project and follow the instructions for initializing the submodules.


### Contributors

The "develop" branch reflects latest code under development. All new development should be against the develop branch of the main dita4publishers project or a specific plugin. All the plugins should have the develop branch set as the default branch.


### Users

The "develop" branch is the latest code under development and may not always be completely regression tested. Use that code at your own risk.

Each release is tagged with the release number.

### Migration Status

Migration of plugins to submodules is complete.
