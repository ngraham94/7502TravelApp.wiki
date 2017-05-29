<!-- vscode-markdown-toc -->
* 1. [Did you screw up somewhere?](#Didyouscrewupsomewhere-0)
* 2. [General Guidelines](#GeneralGuidelines-1)
	* 2.1. [Committing](#Committing-2)
		* 2.1.1. [Word of Warning](#WordofWarning-3)
		* 2.1.2. [What files should you commit?](#Whatfilesshouldyoucommit-4)
		* 2.1.3. [How often should you commit?](#Howoftenshouldyoucommit-5)
		* 2.1.4. [Commit Structure](#CommitStructure-6)
		* 2.1.5. [Why use this style of commit?](#Whyusethisstyleofcommit-7)
	* 2.2. [Branching](#Branching-8)
		* 2.2.1. [How often should you branch?](#Howoftenshouldyoubranch-9)
	* 2.3.1. [What should I name my branch?](#WhatshouldInamemybranch-10)
	* 2.4. [I want to use a good branch name, but it's taken by an inactive branch from     2 months ago. What to do?](#Iwanttouseagoodbranchnamebutitstakenbyaninactivebranchfrom2monthsago.Whattodo-11)
	* 2.5. [Pushing](#Pushing-12)
		* 2.5.1. [How often should you push?](#Howoftenshouldyoupush-13)
* 3.1. [Example of Good Commit Message](#ExampleofGoodCommitMessage-14)

<!-- /vscode-markdown-toc -->
# Team 7502 Reference Document
The committing process is the only real record of project history that occurs on the code level.
Therefore, it is necessary to keep clean (and if necessary) perform additional maintenance.

##  1. <a name='Didyouscrewupsomewhere-0'></a>Did you screw up somewhere?
Skim [Oh shit, Git!](http://ohshitgit.com/)

##  2. <a name='GeneralGuidelines-1'></a>General Guidelines
###  2.1. <a name='Committing-2'></a>Committing
----
####  2.1.1. <a name='WordofWarning-3'></a>Word of Warning
It's tempting to make "compound commits" where you're fixing multiple issues
per commit. Doing so leaves a dirty history. Consequences of compound commits
include hiding changes that might be useful for someone else to know, hiding
your actual work done, and worst of all, leaving hard to read, unintuitive
commits that people have to actually read instead of skim through.

To help satisfy the temptation, create TODO comments telling you to do it later.

Fixing upstream history in Git is still very dangerous, so **fix locally before
you mess the project up!**

Please, *before you push upstream, fix your commit history to adhere to the
following guidelines*

####  2.1.2. <a name='Whatfilesshouldyoucommit-4'></a>What files should you commit?
Only commit files that are used directly by Git/GitHub (such as `.gitignore` or
`README.md`),
source files, and libraries/resources that those source files rely upon.

**IDE-Specific files or binaries do not belong in a Git repository**

To ensure that binaries and IDE-Specific files do not make it to the Git repo,
search on Google for `.gitignore` files related to your IDE or language (Java,
in this case).

####  2.1.3. <a name='Howoftenshouldyoucommit-5'></a>How often should you commit?
* Each commit has to be buildable and runnable, even if minimally
  functional and/or buggy
* Whenever you have something that works
* Whenever your additions pass a test
  * This works **really** well if you write your test cases first, and then
  your code
* If you have any doubts remaining, the rule of thumb is (ideally) anywhere
  from 1-3 times per hour

####  2.1.4. <a name='CommitStructure-6'></a>Commit Structure
##### Summary

This section is mandatory. If you don't like it, `git blame` Linus Torvalds.
Pun intended.

As stated before, be sure to follow these guidelines before merging into a
parent branch

**All of the following guidelines should be followed by the time you're ready
to merge or push**

*It's alright to make crappy, quick commits, but you must cherry-pick, rebase
your work, or otherwise fix your commit history if you choose to do it wrong
the first time*

*Do make it a habit of using these guidelines the first time around, as it will
save you time in the long run.*


* Only up to 50 characters or less
  * Good: `Add ability to parse JSON Objects`
  * Bad: `Add ability to parse JSON database queries from the server`
* Only one simple sentence or fragment
  * Good: `Remove hardcoded references to server`
  * Bad: `Replace hardcoded links to server with variable`
* Present tense, imperative mood
  * Good: `Add options scene`
  * Bad: `Added options scene`
* Should only describe one action
  * Good: `Add options`
  * Bad: `Fix typos and add options`
* Capitalize first letter of first word
  * Good: `Add universal keyboard shortcuts`
  * Bad: `add universal keyboard shortcuts`
* No period at the end
  * Good: `Add universal keyboard shortcuts`
  * Bad: `Add universal keyboard shortcuts.`
* Answers the question **what**
  * Did you:
    * Add/Remove a file?
    * Fix a bug?
    * Implement an algorithm?
    * Implement a method enough to pass a test case?
* Even though it's a description and not a command, phrase it as though it were
a command
  * A good way to do this is to start summaries with verbs like:
    * Add
    * Debug
    * Enhance
    * Fix
    * Introduce
    * Merge
    * Optimize
    * Refactor
    * Remove
    * Rename
    * Revert
    * Simplify
    * Upgrade

##### Description
Leave an empty line between Summary and Description to separate the two

This section is generally optional, but it is still *incredibly* useful for
trying to figure out why a feature has been implemented the way it was, and is
also very handy for trying to figure out the origins of a bug

For the purposes of this group, the "description" section will only be required
in one of two cases:
1) A custom algorithm (one that you wouldn't find in a textbook) has been
implemented
2) When implementing a design feature where objects of classes that are not in
the standard JDK (ones that we've written) are interacting
   * If the interaction is used very commonly in the project and the reasoning
   behind the design decision has been outlined elsewhere in the commit history,
   then saying which interaction is used without justifying it will be
   sufficient

Commits for reformatting code and fixing typos don't need a description

**REMEMBER: THIS SECTION IS NOT FOR YOU IN THE PRESENT; IT'S FOR YOU AND YOUR
  GROUP MEMBERS CODING THROUGH A MIDNIGHT CODING BINGE 2 MONTHS IN THE FUTURE**

* Regardless of which style you use, your lines shouldn't be longer than 72
  characters!
* Bulleted Description
  * Leave an empty line between each bullet
  * Bullets should be asterisks
  * Problem this commit is solving
  * If there was a reason why you implemented your solution over another
  solution, say why
    * If you change an algorithm or method, say why your change is better
    * Following conventions is a valid reason
  * **NOT** how you implemented the solution - we can all read code
  * Side Effects
  * Non-Intuitive Consequences

##### Link
Leave an empty line between Link and Description to separate the two

* Link to the GitHub Issue being addressed by this commit

* Is there none that adequately describes what you've been doing? Make one. It
  will only make you look better in the ZenHub/GitHub statistics.*

####  2.1.5. <a name='Whyusethisstyleofcommit-7'></a>Why use this style of commit?
This is a long-term group project. Therefore, it's hard to keep track of how
certain bugs emerge because it might be caused by someone not understanding how
another person implemented a specific feature months ago. Now suppose that
you're writing this code at 11:47 PM, and you're running into a weird bug.
StackExchange's solution worked when you tested it separately from the rest of
the project, so it must be a result of a side effect. It's 12:32 AM, and you've
finally tracked it down to an obscure file. You skim through the code, but
nothing pops out at you. You perform a `git blame` and find out that it was
written by one of your team mates 3 weeks ago. You check the commit logs and
find out *not only which side effect has been torturing you for 3 hours, but
also why that side effect was there!* You write a quick patch, and the tests
are working. You get to sleep 6 hours when you would have slept 2 hours
otherwise, all because your team mate spent the 3 minutes crafting a detailed
commit message.


###  2.2. <a name='Branching-8'></a>Branching
----
####  2.2.1. <a name='Howoftenshouldyoubranch-9'></a>How often should you branch?
Please, never make a direct commit to master - Always merge into master!

*Note: If a branch only contains a single commit and master hasn't been updated
  since you started working on your patch, then what will often happen is
  that Git will pretend like you never created a separate branch. However,
  it is still a good idea to create separate branches in case you need to
  add another commit on top of the one you made, no matter how small!*

Branch when you are working on anything that:
* Has a GitHub issue associated with it
* Only you or your subgroup will be working on, be it a single feature or class
  or method

**Branch when there's a chance of stepping on someone else's toe.
  If stepping on someone else's toe isn't likely, don't make any branch more
  specific than feature.**

**Bug fixes are considered features!**

If there is a chance of stepping on other people's work, consider making a
branch for:
* The GitHub issue you are currently working on
* Fixing a bug
* (If we split into subgroups) the immediate task your subgroup is working on
* Even if you're in a subgroup, the immediate task you are working on
  individually

The word "task" has been used several times already - What can a task be?
* Any feature you're working on (including bug fixes)
* Any class you're working on
* Any method you're working on

**Solving merge conflicts is much easier than sorting out conflicting commits**

###  2.3.1. <a name='WhatshouldInamemybranch-10'></a>What should I name my branch?
Name your branch either after the feature/subfeature you're implementing, or if
that's taken, the item you're modifying

###  2.4. <a name='Iwanttouseagoodbranchnamebutitstakenbyaninactivebranchfrom2monthsago.Whattodo-11'></a>I want to use a good branch name, but it's taken by an inactive branch from     2 months ago. What to do?
Delete the old, inactive branch and make a new branch. Branches are effectively
pointers to a string of commits. However, be aware that by deleting a branch,
you are deleting progress that hasn't yet been merged into another branch!

###  2.5. <a name='Pushing-12'></a>Pushing
----
####  2.5.1. <a name='Howoftenshouldyoupush-13'></a>How often should you push?
* When your code adheres to quality and style standards
  * *This is especially true for when you merge two branches*
* When you've checked **and tested** changes to the git history (cherry-picking,
  rebasing, etc)
* When you're done with a coding session and have good quality commits
* When you need to share your committed progress with a group mate

Please memorize this by heart:

Code that is merged into a parent branch and pushed to the repository is very
hard (and often dangerous) to fix. However, fixing problems locally before it
messes up someone's workflow is easier to fix.

##  3.1. <a name='ExampleofGoodCommitMessage-14'></a>Example of Good Commit Message

    Add extra ShortcutHandler to MapPinList

    * Recently added keyboard shortcut to show Water Quality reports from
      currently selected Google Maps pin wasn't being detected.

    * Added WaterQualityReportShortcutHandler to MapPinList's
      ObservablesList, as per convention and adherence to Observer pattern.

    * Fires a debug-tier logging event on detection of the
      update-report-scene keyboard shortcut.

    [Link to GitHub issue]