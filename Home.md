This is the master project for DITA for Publishers project. It will eventually contain materials that apply to the project as a whole, with references to submodules managed as separate repositories, either here in the dita4publishers organization or elsewhere, such as the DITA Community organization or other projects.

### The Plugins are Git Submodules

Note that each plugin is a separate git repository, defined as submodules to the main dita4publishser project (this project). The easiest way to get this repository and all of the submodules is to clone this repository using git's `--recursive` flag: 

    git clone https://github.com/dita4publishers/dita4publishers --recursive

Or you can selectively use individual plugins in your environment.
The general process for making git submodules is here: <http://stackoverflow.com/questions/359424/detach-subdirectory-into-separate-git-repository/17864475#17864475>

See the project Web site for complete documentation <http://www.dita4publishers.org/dita4publishers>

See [[Working With Submodules]] if you need to work with the project source code.

NOTE: As of 21 Sept I am still working on getting proper release packaging in place for use with GitHub. Note that if you download the Zip of this project you will *NOT* get the plugins. The easiest thing to do is to locally clone the project and follow the instructions for initializing the submodules.


### Contributors

The "master" branch reflects latest code under development. The "rc" branch reflects latest official "release candidate" releases. For each RC release there is also a corresponding branch. The rc-specific branches will be cleaned up once an official release is made.

### Users

The "master" branch is the latest code under development and may not always be completely regression tested. Use that code at your own risk.

The "rc" branch and release-specific RC branches reflect tested release candidates. Please use those branches for code you plan to use in production.

### Migration Status

WEK: As of 29 Aug 2014 I am in the process of slowly migrating the toolkit plugins so that each plugin is its own project within the dita4publishers organization. These moved plugins are all named "org.dita4publishers.*".

Because the original D4P repository is so large I am not trying to retain the original version history for the plugins when I move them. That history will continue to be available in various places, including the SourceForge git repo (and any clones of it).
