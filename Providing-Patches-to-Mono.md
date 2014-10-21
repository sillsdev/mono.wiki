For FieldWorks and our other applications we use a custom mono version that contains fixes that haven't made it in the official mono version yet (at least not in the particular version we're using).

However, the goal is to have our custom mono as close as possible to the official one so that we benefit from bug fixes and enhancements made in the official version.

Unfortunately this means a little more effort when fixing bugs because it means fixing the bug in our version and then reapplying the patch on the master branch in the official mono repo and submitting a pull request.

This document outlines a suggested workflow and contains instructions on how to set up your environment.

## Content

[Definitions](#definitions)

[One-time setup](#one-time-setup)

[Fixing Mono Bugs](#fixing-mono-bugs)

[Unit tests in Mono](#unit-tests-in-mono)

### Definitions

_origin_ - Our custom mono repo (https://github.com/sillsdev/mono). All patches should end up in the _develop_ branch; patches should be submitted through [_gerrit_](https://gerrit.lsdev.sil.org).

_upstream_ - The official mono repo (https://github.com/mono/mono). Patches should be based on the _master_ branch and submitted through pull requests.

_myfork_ - Your personal fork of the upstream mono repo where you upload fixes for the upstream repo.

## One-time setup

You will need to work with three different remotes as mentioned above. Start by forking the upstream mono repo: login on github, then go to https://github.com/mono/mono and click the button labeled "Fork". Afterwards run the following commands (replacing _&lt;gerritusername&gt;_ and _&lt;githubusername&gt;_ with your gerrit/github user name):

    git clone https://github.com/sillsdev/mono
    cd mono
    git remote set-url --push origin \
	    ssh://<gerritusername>@gerrit.lsdev.sil.org:59418/mono
    git config remote.origin.push "+refs/heads/*:refs/for/develop/*"
    git remote add upstream https://github.com/mono/mono
    git remote add myfork git@github.com:<githubusername>/mono.git

You'll also need the _commit-msg_ hook that creates Change-Id lines in your commit - necessary for patches submitted through gerrit:

    curl -Lo .git/hooks/commit-msg \
	    https://gerrit.lsdev.sil.org/tools/hooks/commit-msg


## Fixing Mono Bugs

Please familiarize yourself with the [Mono coding guidelines](http://mono-project.com/Coding_Guidelines) since the coding format is significantly different from what we usually use and also from the default style of Visual Studio.

You'll need to work on multiple branches. The goal is to get the bug fix in the upstream mono which means we’ll have to submit a pull request that can be applied to one of the upstream branches (usually the _master_ branch). But we also want to have the patch in our custom mono which means you’ll have to make the changes in _develop_ as well.

There are two possible approaches:

a) [fix the bug in _master_ first, then cherry-pick (and adjust) the patch on _develop_](#approach-a-fix-the-bug-in-master-first)

b) [fix the bug in _develop_ first, then cherry-pick onto _master_](#approach-b-fix-the-bug-in-develop-first)

### Common steps

* pull upstream changes: `git fetch upstream`

* check if the bug is still happening on the _master_ branch. If not identify the commit that fixed it and cherry-pick that onto _develop_.

* check if there is already a bug report on https://bugzilla.xamarin.com or https://bugzilla.novell.com. If not create a new bug on https://bugzilla.xamarin.com.


### Approach A: Fix the bug in _master_ first

* checkout master branch:

    `git checkout master`

    `git pull --rebase upstream master`

* create a new feature branch named after the bug number in [Bugzilla](https://bugzilla.xamarin.com):

      `git checkout -b bug-12345`

* create and commit a unit test that demonstrates the problem. Please mention the bug number in the commit message.

* create and commit a fix for the bug. Please mention the bug number in the commit message.

* run all tests and make sure there are no additional failures introduced by your patch:

    `make run-test`

* run your new unit tests on Windows (with .NET) and make sure they pass

* push your feature branch to _myfork_:

    `git push myfork bug-12345`

* Open _myfork_ github page in a browser (https://github.com/(githubusername)/mono) and create a pull request from _&lt;githubusername&gt;:bug-12345_ branch (head fork) to _mono:master_ (base fork).

* Add a comment to the bug report that links the pull request

* Send an email to the [mono-devel list](http://lists.ximian.com/mailman/listinfo/mono-devel-list) notifying them about the pull request

* If you need to improve your patch based on comments in the pull request or the mailing list, you can amend the commits in your _bug-12345_ branch and then force-push to myfork again. This will automatically update the pull request. This is fairly safe to do since you work in a separate branch in your fork, so it is very unlikely that anyone else based some work on your change.

      `git push -f myfork bug-12345`

* Once the pull request got merged you can delete the _bug-12345_ branch. The pull request page on github will have a button that allows you to do that.

* To get the fix on the _develop_ branch, you'll need to check out the develop branch and create a separate feature branch based on develop:

     `git checkout develop`

  `git pull --rebase origin develop`

  `git checkout -b feature/bug-12345`

* Then cherry-pick the commits that contain your fix and the unit tests:

      `git cherry-pick bug-12345^`

      `git cherry-pick bug-12345`

* Run the unit tests and make sure they don't introduce new failing tests

      `make run-test`

* Upload the commits for code review:

      `git push origin feature/bug-12345`

  or

      git push origin feature/bug-12345:refs/for/develop/bug-12345

### Approach B: Fix the bug in _develop_ first

* checkout _develop_ branch:

      `git checkout develop`

	 `git pull --rebase origin develop`

* create a new feature branch named after the bug number in [Bugzilla](https://bugzilla.xamarin.com):

      `git checkout -b feature/bug-12345`

* create and commit a unit test that demonstrates the problem. Please mention the bug number in the commit message.

* create and commit a fix for the bug. Please mention the bug number in the commit message.

* run all tests and make sure there are no additional failures introduced by your patch:

	  `make run-test`

* run your new unit tests on Windows (with .NET) and make sure they pass
	  
* Upload the commits for code review:

      `git push origin feature/bug-12345`

  or

      git push origin feature/bug-12345:refs/for/develop/bug-12345
  
* To get the fix on the _master_ branch, you'll need to check out the master branch and create a separate feature branch based on master:

      `git checkout master`

	  `git pull --rebase upstream master`

	  `git checkout -b bug-12345`

* Then cherry-pick the commits that contain your fix and the unit tests:

      `git cherry-pick feature/bug-12345^`

	  `git cherry-pick feature/bug-12345`

* Run the unit tests and make sure they don't introduce new failing tests

      `make run-test`

* push your feature branch to _myfork_:

      `git push myfork bug-12345`

* Open _myfork_ github page in a browser (https://github.com/(githubusername)/mono) and create a pull request from _&lt;githubusername&gt;:bug-12345_ branch (head fork) to _mono:master_ (base fork).

* Add a comment to the bug report that links the pull request

* Send an email to the [mono-devel list](http://lists.ximian.com/mailman/listinfo/mono-devel-list) notifying them about the pull request

* If you need to improve your patch based on comments in the pull request or the mailing list, you can amend the commits in your _bug-12345_ branch and then force-push to myfork again. This will automatically update the pull request. This is fairly safe to do since you work in a separate branch in your fork, so it is very unlikely that anyone else based some work on your change.

      `git push -f myfork bug-12345`

* Once the pull request got merged you can delete the _bug-12345_ branch. The pull request page on github will have a button that allows you to do that.

## Building Mono

After switching between _master_ and _develop_ branch it might be necessary to rebuild mono. Before switching the branch, run `make clean`. After switching branches, run:

	git submodule update --init --recursive
	./autogen.sh --prefix=/usr/local
	make
	sudo make install

## Unit tests in Mono

The unit tests for an assembly that is part of the class library can be found in a _Test_ subdirectory of the assembly. For example, the class `XslTransform.cs` can be found in the directory `mcs/class/System.XML/System.Xml.Xsl` which is part of the `System.XML` assembly. The unit tests can be found in `mcs/class/System.XML/`**Test**`/System.Xml.Xsl`.

All tests can be run with:

    make run-test
or

	make check

but it is also possible (and much faster) to run the tests for a specific assembly only:

    cd mcs/class/System.XML
	make run-test

Unit tests for other parts of Mono (e.g. compiler) are in different places and not all of those tests use NUnit. Please check the [Mono website](http://mono-project.com/Contributing) for more information.