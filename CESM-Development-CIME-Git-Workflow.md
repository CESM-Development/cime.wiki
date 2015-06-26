# CESM-Development/CIME Git Workflow
** UNDER CONSTRUCTION **

## Table of Contents

### Introduction
`$ git help`

`$ git help [COMMAND]`

`$ git --version`

`$ module load git`

### General Workflow
**1. Configure Git (one time)**

Required settings:
`$ git config --global user.name "Your Name"`

`$ git config --global user.email you@yourdomain.com`

`$ git config --global push.default simple`

Convenient (but not required) settings:

`$ git config --global color.ui true # note - true is the default`

`$ git config --global core.editor [editor of your choice: emacs, vi, vim, etc]`

`$ git config --global diff.algorithm histogram`

**2. Forking the CIME GitHub repository (usually just one time)**

**3. Creating a local CIME repository**

`$ git clone https://github.com/username/cime [local-repo-name]`

`$ cd [local-repo-name]`

**4. Create a branch in your local CIME repository**

To see what branches are available locally:

`$ git branch --list`

To see what tags are available:

`$ git tag --list`

To see all branches locally and remotely:

`$ git branch --list --all`

To create a branch locally:

To create a new branch from the master and check it out:

`$ git checkout master`

`$ git branch my-new-feature`

`$ git checkout my-new-feature`

`$ git checkout -b my-new-feature master`

To create a new branch starting from an existing tag or branch, and check it out:

`$ git branch my-old-feature some-tag-or-branch`

`$ git checkout my-old-feature`

`$ git checkout -b my-old-feature some-tag-or-branch`

To switch to an existing branch:

`$ git checkout my-new-feature`

To delete an existing branch:

`$ git checkout my-old-feature`

`$ git branch -d my-new-feature`

**5. Make a change and then commit that change locally**

`$ git status`

`$ git add filename1 filename2`

`$ git status`

`$ git reset filename2`

`$ git status`

`$ git checkout filename2`

`$ git rm filename3`

`$ git mv path/to/source destination/path`

`$ git commit`

`$ git tag -a [tagname]`

`$ git tag -d [tagname]`

**6. Determining what has changed using diff**

To see the difference between the working copy and staging area:

`$ git diff`

To see the difference between the staging area and the head of the branch:

`$ git diff --staged`

To see how the working copy differs from the head of the branch:

`$ git diff HEAD`

To see the difference between the working copy and a tag (or branch):

`$ git diff cimex.y.z`

To view a summary of the overall state of your local repo:

`$ git status`

**7. Updating your local repo with the latest changes**

`$ git remote add upstream https://github.com/CESM-Development/cime`

To get the latest data from the GitHub remote:

`$ git fetch origin`

`$ git fetch upstream`

**8. Merge upstream changes into your local branch**

`$ git merge upstream/master`

**9. Push your branch back to the remote GitHub fork (“origin”)**

`$ git push origin my-new-feature`

`$ git push origin feature-v01`

`$ git fetch origin`

`$ git branch my-new-feature origin/my-new-feature`

**10. Submit a pull request to merge your branch back into the upstream remote**

To create a new tag after accepting a pull request

`$ git tag -a <tagname>`

`$ git push origin <tagname>`

**11. Update the test database plans pages**

**12. Using git subtrees**

Managing Externals in CIME using git subtrees

Some Terminology

1. Merge changes from external into CIME subtree (typical workflow)

`$ git remote add -f --tags <external_name> <external_url>`

`$ git subtree pull --squash --prefix=externals/<external_subdir> <external_name> <external_commit>`

`$ git commit`

2. Push changes from a CIME subtree upstream to an external repo

`$ git remote`

`$ git remote add -f --tags <external_name> <external_url>`

`$git subtree push --prefix externals/<external_subdir> <external_name> <external_mergebranch>`

Advanced Topics

1. Insert new external subtree into CIME (one-time setup)
$ git remote add -f --tags <external_name> <external_url>
$ git subtree add --squash --prefix=externals/<external_subdir> <external_name> <external_commit>
$ git commit
2. Replace original (unmodified) CIME code with external subtree (one-time setup)
$ cd <external-subdir>
$ git diff --name-only <tag_name>
$ git remote add -f --tags <external_name> <external_url>
$ git remote add -f --tags MCTorigin https://github.com/MCSclimate/MCT
$ git rm -r <external-subdir>
FAQs
$ git help
$ git help <COMMAND>
$ git help tag


Introduction

This document describes the Git and GitHub workflow for developers of the CESM fork of the Common Infrastructure for Modeling the Earth (CIME). As a basis for common understanding of the CESM CIME workflow, we recommend all developers start by reading, at a minimum, chapters 1-3 of the online Pro Git book. The first two sections of chapter 6 may also help you to get acquainted with GitHub.

Once familiar with the basic concepts of git, these commands are available for quick reference.
$ git help
$ git help <COMMAND>

This workflow assumes that you already have your own personal GitHub account, and that you are using Git 2.0 or later. To check the version of Git:

$ git --version

On some systems, you may need to load a module. On yellowstone, the command is

$ module load git

(Note that on yellowstone as of May 2015, version 1.7.1 seems to be the default version at login, but “module load git” switches this to version 2.3.0). 

Figure 1 below graphically illustrates some of the transactions that take place when interacting with local and remote repositories. Terms referenced in the figure are also referred to throughout this document as follows:

upstream
CESM-Development/CIME github or remote repository
origin
Personal fork of the upstream repository
local
The local repository on a particular machine

	  Figure 1


General Workflow
1. Configure Git (one time)

Git needs to be configured once locally on each machine for each developer. The global configuration file is stored in $HOME/.gitconfig.

Required settings:

$ git config --global user.name "Your Name"
$ git config --global user.email you@yourdomain.com
$ git config --global push.default simple 

The “push.default simple” configuration ensures that only the currently checked out local branch will be pushed to the remote repository (i.e. your fork on GitHub). This setting is unnecessary for Git 2.0 or later, but it helps when using a slightly older version. If there is a problem with this setting, it may be because your version of Git is very out-of-date, and you need to find or acquire a new version on your system.

Convenient (but not required) settings:

$ git config --global color.ui true # note - true is the default
$ git config --global core.editor [editor of your choice: emacs, vi, vim, etc]
$ git config --global diff.algorithm histogram

Note that if you use typical *nix environment variables to set an editor (e.g. using $EDITOR), Git will pick that up automatically even if you don’t add a setting to .gitconfig.

The diff.algorithm option will generate better patches than the default.

TODO: Git needs to be setup once per clone to use any CIME specific commit templates and hooks.

See also: Pro Git, section 1.6
2. Forking the CIME GitHub repository (usually just one time)

Fork a copy on GitHub from the upstream repo by going to 

https://github.com/CESM-Development/cime

and clicking on the “Fork” button in the upper right corner of the repository’s main page. Choose your personal GitHub user account when creating a new fork.

See also: Pro Git section 6.2

3. Creating a local CIME repository

Clone the remote fork to your local machine. The GitHub fork is your “origin” and the local repository is referred to as “local repo-name”.

$ git clone https://github.com/username/cime [local-repo-name]
$ cd [local-repo-name]

If you don’t specify a local-repo-name on the command line then the default directory created is “cime”. For this document, we assume that the “local” directory is called “cime”. 

See also: Pro Git, section 2.1
4. Create a branch in your local CIME repository

First, query your local and remote repo for available branches.
To see what branches are available locally:
$ git branch --list 

To see what tags are available:
$ git tag --list

To see all branches locally and remotely:
$ git branch --list --all
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/jedwards/mctupdate
  remotes/origin/master

To create a branch locally:

All changes should be carried out on a branch. Changes include:
the addition of a new feature (subcomponent/feature) 
fixing a bug (subcomponent/bug_fix)
documentation
new tests

To create a new branch from the master and check it out:
$ git checkout master
$ git branch new-branch
$ git checkout new-branch

-- or --

$ git checkout -b new-branch master

To create a new branch starting from an existing tag or branch, and check it out:
$ git branch some-old-tag-or-branch new_branch
$ git checkout new_branch

-- or --

$ git checkout -b new_branch some-old-tag-or-branch

To switch to an existing branch:
$ git checkout new-branch

[Note: It is also possible to check out a tag this way, but this leaves you in a “detached HEAD” state, where changes you make and commit can be lost unless you make a new branch for them. Unless you are sure that you will make no changes in your working directory (e.g. because you just want to look at or archive the code without running it) you should make a branch instead of checking out the tag directly!]

To delete an existing branch:
$ git checkout my-old-feature
$ git branch -d my-new-feature

See also: Pro Git, section 2.6 and Pro Git, section 3.1

5. Make a change and then commit that change locally

Git has a working copy (what is on the file system) and a staging area (what is actually going to be committed). They are not the same.

Here’s a workflow scenario for making changes.

First, you make changes to “filename1” and “filename2”. You check that these files are changed (and are the only changes):
$ git status

You want to stage the changes for the next commit:
$ git add filename1 filename2
$ git status

Actually, you’ve changed your mind, so you don't want the changes in “filename2” committed:
$ git reset filename2
$ git status

You decide to throw out these changes to “filename2” and restore the original version in your working copy:
$ git checkout filename2

You want to stage removal of “filename3” for this commit as well:
$ git rm filename3

To stage moving working copy file or directory to a new location:
$ git mv path/to/source destination/path

Here’s a prototype of a workflow for converting a SVN CESM external into the git local repo.
https://github.com/bandre-ucar/cime-dev-tools

Finally, you can commit the staging area:
$ git commit

Optional step - To tag the committed change:

$ git tag [tagname]

To delete an existing tag:
$ git tag -d [tagname]

Local tag naming conventions can be whatever is most helpful to your development workflow. Production release tagging should follow semantic versioning conventions. See Semantic Versioning 2.0.0 for details.

6. Determining what has changed using diff

There are 3 different types of “snapshot” in the local repo at any given moment:
the working copy
the staging area for the next commit
a commit such as the HEAD of a branch, a tag, or an arbitrary commit

To see the differences between any 2 of the 3 states, use one of the following commands.
To see the difference between the working copy and staging area:
$ git diff 

To see the difference between the staging area and the head of the branch:
$ git diff --staged 

To see how the working copy differs from the head of the branch:
$ git diff HEAD

To see the difference between the working copy and a tag (or branch):
$ git diff cimex.y.z

To view a summary of the overall state of your local repo:
$ git status

See also: Pro Git, section 2.2
7. Updating your local repo with the latest changes

To update your local repo with the latest changes from the CESM development repo, you should add a remote on the command line.

$ git remote add upstream https://github.com/CESM-Development/cime

This adds “upstream” as an alias for the URL “https://github.com/CESM-Development/cime”.

To get the latest data from the GitHub remote:
$ git fetch origin

--or--
$ git fetch upstream

If you clone a repository, the command automatically adds that remote repository under the name “origin”. So “git fetch origin” fetches any new work that has been pushed to that server since you cloned it (or last fetched from it).

It’s important to note that the git fetch command only pulls the data to your local repository – it doesn’t automatically merge it with any of your work, or modify what you’re currently working on. You have to merge it manually into your work when you’re ready.

See also: Pro Git section 2.5
8. Merge upstream changes into your local branch

Now that the local repo is updated with upstream information, you can merge those changes into a local branch.
$ git merge upstream/master

See Pro Git section 3.2 or the “git help merge” command for details regarding managing merging conflicts. 

9. Push your branch back to the remote GitHub fork (“origin”)

When you push a branch back to origin, it updates the branch in your GitHub repo with all the commits you’ve made since you last pushed or pulled that branch. (For a new branch, this means all the commits made locally since you created the branch.)

To push a branch, simply use a command like this:
$ git push origin my-new-feature

You will be prompted for your GitHub username and login. You can check the GitHub website for your fork to make sure that it reflects the changes.

If you want to share a tag, you can use the same command:
$ git push origin feature-v01

If you are working on or testing the same changes on multiple machines, you may want to push a branch to your GitHub fork, then pull that same branch on a different machine and refine it there. Assuming that you’ve cloned your fork on another machine, you can fetch the branch you pushed to GitHub and make a local version of the branch like this:
$ git fetch origin 
$ git branch my-new-feature origin/my-new-feature

See also: Pro Git section 3.5

10. Submit a pull request to merge your branch back into the upstream remote

From the GitHub web site, directly after a git push origin command, there are numerous options for submitting a pull request for your branch. You can always click on the “Pull Request” links and associated icons to issue a pull request. For 

See also: Pro Git section 6.2

To create a new tag after accepting a pull request

There are several ways to accomplish the main goal of creating a new CIME tag… but the prefered technique outlined below is recommended because it includes the most information in the repository itself (that is also visible on the website):

Accept pull request via web interface

Make sure your local repository is up-to-date with latest master from CESM-Development/cime

In local repo, make a new annotated tag [probably of the form cimeX.Y.Z]
$ git tag -a <tagname>

This will bring up whatever is set as core.editor so you can write a brief commit log

Push your new tag back to CESM-Development/cime
$ git push origin <tagname>

Update the plans page for the appropriate alpha tag [for consistency, copy / paste your commit log from (3) into the Note field]

11. Update the test database plans pages

For CSEG (CESM Software Engineering Group) developers, the Test and Porting database (testdb) should be updated with the planning notes regarding any changes that will be (or have been) added to the CIME upstream master via pull requests, in order for those changes to be included in a CESM alpha, beta or release tag. 

We will use the plans page to determine the order in which pull requests are honored. The person who completes and closes the pull request is also responsible for making the tag. 

Contributors from outside of the CSEG group should enlist a CSEG sponsor for their contribution, this sponsor will be responsible for adding the planned contribution to the testdb.   

Use the widget on the right side of GitHub web interface to view the Subversion URL for the repository (in this case, “https://github.com/CESM-Development/cime”). You have to add “tags/[tag-name]” to this URL to get a reference to this particular tag for use in the database. For example, the Subversion URL for CIME 1.0.0 is:

https://github.com/CESM-Development/cime/tags/cime1.0.0

You cannot use the URL in your browser address line, as this is not correct for integration with Subversion where CIME is treated as a GitHub external. 


Using git subtrees
Managing Externals in CIME using git subtrees
There are currently a number of external repositories managed in CIME as git subtrees. These include MCT, PIO, and genf90. A subtree is part of the repository whereas a fork is a copy of the repository. When you fork off the CIME repo, you automatically get copies of the subtrees managed under the CIME repo. 

This page is for integrators who will be bringing in code or changes to code from an external repository into CIME or to contribute changes made in CIME back to the upstream external. There are two workflows related to creating the initial git subtree within CIME:  Inserting in a new external into CIME as a subtree, and replacing original CIME code with an external subtree. There are two workflows for working with an established git subtree:  merging in changes from an external into a CIME subtree, and pushing changes from a CIME subtree back to an external. Each workflow is outlined below followed by sections showing details for various workflow step types. Read the conditions at the top of each workflow to be sure to choose the correct one.
Some Terminology


<external-subdir>
refers to the place in the CIME tree where the external code resides (or will reside).
<external_name>
is a name you give to the external so that you can refer to the external repository. Note that <external_name> can be a branch name, a commit, or a tag name.
<external_url>
is the URL for the external repository.
<external_commit>
refers to a branch name (<external_url>/<branch_name>), a commit, or a tag name from the external repository.
<external_branchname>
refers to local branch created with git subtree split. In preparation for merging with an upstream repository.
<external_mergebranch>
refers to the branch on the external used for merging changes. Depending on the rules for the external, this may be master or an integration branch.

1. Merge changes from external into CIME subtree (typical workflow)

This workflow may be used repeatedly anytime new work is to be moved from an external into a CIME subtree.
Create and switch to a branch in which to conduct the work as described in General Workflow above.

Add external git repo to as a remote in your local repository copy 
 	$ git remote add -f --tags <external_name> <external_url>
 
Merge  from external git repo to local CIME  
  	$ git subtree pull --squash --prefix=externals/<external_subdir> <external_name> <external_commit>

Commit the change 
$ git commit

Test and submit a pull request as described in the General Workflow

Tag the commit
2. Push changes from a CIME subtree upstream to an external repo

This workflow is to be used any time changes to a CIME subtree should be pushed to the upstream external repository. For example, consider a bug fix made in the CIME MCT code. This workflow would allow contributing that fix upstream to MCT. Note that this workflow should not be used for the case where the CIME subdirectory was not brought into CIME as a subtree. That workflow is beyond the scope of this document.

If necessary, add remote for updated external
$ git remote 

If your remote is not listed, add it with 
$ git remote add -f --tags <external_name> <external_url>

Push to the upstream external repository 
$git subtree push --prefix externals/<external_subdir> <external_name> <external_mergebranch>

Follow other procedures for updating the external. These rules may differ depending on the particular external workflow.

Advanced Topics
1. Insert new external subtree into CIME (one-time setup)

This workflow should only be used if CIME decides to adopt code from a new external. The resulting subtree will be a new subdirectory within CIME. This will typically be done once to be followed by the 'Merge Changes' workflow below.

Create and switch to a branch in which to conduct the work.

Add external git repo to as a remote in your local repository copy
$ git remote add -f --tags <external_name> <external_url>

Add code from external git repo to CIME 
$ git subtree add --squash --prefix=externals/<external_subdir> <external_name> <external_commit>

Commit the change
$ git commit

Test using stand-alone CIME driver tests. See the github CIME Development Guide wiki for details.

Submit a pull request

Tag the commit

2. Replace original (unmodified) CIME code with external subtree (one-time setup)

This workflow should only be used if CIME code is being replaced with code from an external. This will typically be done once to be followed by the '2. Push changes' workflow above although it may also be used to bring in major external changes (e.g., upgrade to PIO 2).

Verify that the external code in the CIME repository has not been modified since the initial commit (
$ cd <external-subdir>
$ git diff --name-only <tag_name>

If there are changes (non-blank output), follow the 'Merge changes from external into CIME subtree' workflow below (unless the changes are deemed not necessary).

Create and switch to a branch in which to conduct the work.

Add external git repo as a remote in your local repository copy 
$ git remote add -f --tags <external_name> <external_url>

Example:  
$ git remote add -f --tags MCTorigin https://github.com/MCSclimate/MCT

Remove the code from your working copy 
$ git rm -r <external-subdir>

Do step 1 “Insert new external subtree” above.




FAQs

Many questions can be answered by using the following resources.
From the web:
search the Pro Git on-line reference using the Search Entire Site search box.
search the Github help site by clicking on the Help link in the top menu.
For CIME specific help, see this document and the Github CIME wiki.

From the command-line:
$ git help
$ git help <COMMAND>

Beware, you may need to look in both places as the command line help documentation may not be up-to-date with the web documentation and visa-versa. For example, if you want to know how to sort the list of tags from a git command line
$ git help tag

doesn’t include the --sort option but the web documentation does and states:

“--sort=<type>
Sort in a specific order. Supported type is "refname" (lexicographic order), "version:refname" or "v:refname" (tag names are treated as versions). The "version:refname" sort order can also be affected by the "versionsort.prereleaseSuffix" configuration variable. Prepend "-" to reverse sort order. When this option is not given, the sort order defaults to the value configured for the tag.sortvariable if it exists, or lexicographic order otherwise. See git-config[1].”


