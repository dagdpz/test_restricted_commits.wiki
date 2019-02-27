Welcome to the test_restricted_commits wiki!

This test repo demonstrates the restricted commits - dag members have write access, but cannot push directly to master - they have to create a working branch from current master, edit it, commit, push, and then create pull request. From GitHub desktop, you will be taken to GitHub.com (where you have to log in with your GitHub account) and there you complete pull request.


This is implemented via branch rules and CODEOWNERS file.

![](https://dag-wiki.dpz.eu/lib/exe/fetch.php?w=800&tok=442c1b&media=restricted_commits_master_branch_settings.png)
https://help.github.com/en/articles/enabling-branch-restrictions