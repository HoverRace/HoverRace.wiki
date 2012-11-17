The HoverRace project uses [Git](http://git-scm.com/) for version control, hosted at [GitHub](https://github.com/).

# Getting a copy

The project page at GitHub is here: <https://github.com/HoverRace/HoverRace>

New to Git or GitHub?
 * [Set up Git](https://help.github.com/articles/set-up-git)
 * [Forking the repository](https://help.github.com/articles/fork-a-repo)

**If you just want to grab the source code to browse or tinker with:** From the command line, the following command can be used to check out the source from Git:

    git clone https://github.com/HoverRace/HoverRace.git

Once that is all complete, the next step is to set up the [Development Environment](Development-Environment) correctly.

# Checking in code and Git etiquette

When you have made a change or fixed a bug, and want to submit your changes, you will need to have an GitHub account.  See [Forking the repository](https://help.github.com/articles/fork-a-repo) for all you need to know about how to create a pull request so we can merge in your changes.

When you do check in code, please try to follow the guidelines below:

 * **Don't break the build!** - if your code does not compile under the standard development environment, then it shouldn't be checked in yet!  Make sure it all works before you check it in.

 * **Smaller changes are better** - one commit that fixes 50 bugs makes it more difficult for people looking at the code diffs to understand which changes fix which bugs.

 * **Meaningful log entries** - you don't strictly have to follow the [model for Git commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html), but it helps!

 * **Consistent formatting** - try to follow the [Coding Standards](Coding-Standards) if possible.

Don't be scared though -- if you break the rules, nobody is going to send you death threats.  Unfortunately, as much as we might like to believe so, the future of the world does not revolve around whether the HoverRace trunk builds or not.