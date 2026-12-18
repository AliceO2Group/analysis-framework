---
sort: 6
title: Contributing to the repository
---

# Contributing to the repository

In order to start contributing to the O2Physics code you first have to
[fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
the
[O2Physics repository](https://github.com/AliceO2Group/O2Physics)
on GitHub and add the URL of your fork as the `origin`
[remote repository](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories)
in your local Git repository.

Please use your full name in your Git configuration and on your GitHub account so that your contributions can be linked to you easily.

```instruction
Before starting to write your first piece of code, please get familiar with the
 [O2 coding, naming and commenting guidelines](https://github.com/AliceO2Group/CodingGuidelines)
 and also check for more detailed instructions from your [PWG](../advanced-specifics/README.md).
```

```note
See the [Tools](../tools/README.md) section for further instructions and for suggestions on tools that can make your work with the O2Physics analysis framework much more effective.
```

In order to contribute new code to the central repository, please follow these steps:

- Update your O2Physics installation.
- If you are adding a new workflow:
  - Place your `cxx` file in the appropriate directory (see the [O2Physics repository structure](theo2physicsrepo.md)).
  - Add the workflow compilation instructions in the `CMakeLists.txt` (you can clone one of the existing `o2physics_add_dpl_workflow` blocks).
    Follow the `kebab-case` naming convention of the executables (i.e. lowercase words separated by hyphens).
- [Compile O2Physics](installing.md#building-partially-for-development-using-ninja) with your changes.
  - Make sure the compilation of your code does not produce any errors or warnings.
  - In case you added a new workflow, the newly created executable will have the name you specified on the `o2physics_add_dpl_workflow` line, prefixed with `o2-analysis-<xx>-`, where `<xx>` corresponds to the `PWG<XX>` folder your file is in.
- Test your code.
  - Verify that the new code runs successfully and without warnings or errors.
  - Validate the output of the new code.
- Commit your changes and push them to your remote fork repository on GitHub.
  - See [How to write a Git commit message](../gettingstarted/gitbasics.md#how-to-write-a-git-commit-message).
- [Create a pull request (PR)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
  from your fork repository to the main repository.

See also the comprehensive guide through the [GitHub flow](https://docs.github.com/en/get-started/quickstart/github-flow) for a more detailed overview of the contribution steps.

## Pull requests

Each PR is
[tested for formatting, coding and compilation issues](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)
and needs to be
[reviewed](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
and
[approved](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews)
by the code owners before it can be
[merged](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request).

If your changes are not ready for review or merging yet but you still want to create a PR, please use the option
["Create _draft_ pull request"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests)
which will not notify the code owners nor trigger the compilation checks.
A draft pull request can later be turned into a normal PR using the
["Ready for review"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review)
button.

### Keep pull requests small and focused

- Create one PR per feature, i.e. do not mix big unrelated code changes (e.g. add a new workflow file and add histograms in another workflow).
- Keep in mind that the larger a PR is, the longer it takes to review it, especially when a new workflow is being added.

### Give your pull request a short and meaningful title

- The title should be a brief summary of _what_ was changed and _where_.
  - To specify _where_, you can use a prefix with the name of the file or of the analysis or of the framework component.
  - A tag prefix with names of concerned directories is added automatically. (See [Automatic checks](#automatic-checks).) It can be extended with additional details using `,` (e.g. JIRA ticket) or `/` (for subdirectory names).
  - Example: "[PWGHF/D2H] taskD0: Add centrality histogram"
- Further details (e.g. _why_ this change is needed or related links) can be provided in the description below the title.
- Examples of too vague titles: "Test", "Fix bug", "Add new parameter", "Update cuts", "Improve code".
- See [How to write a Git commit message](../gettingstarted/gitbasics.md#how-to-write-a-git-commit-message).

### Do not duplicate pull requests

- Duplicating a PR duplicates review efforts and usage of testing resources and it almost certainly does not solve your problem.
- Use `git push` to update your PR. (Avoid `--force` if possible. See [Pull request review](#pull-request-review).)
- Exception: Replacing a PR makes sense, if the PR contains unwanted unrelated changes which have notified unrelated code owners and you want to stop spamming them further.

### Automatic checks

Pull requests are tested with automatic continuous-integration (CI) checks which get restarted whenever the commits in the PR change.

The CI checks evaluate:

- Compilation: Verifies that the code compiles without problems on the main supported platforms (AlmaLinux 9, macOS 26 ARM).
  - Compilation warnings are not tolerated in PRs.
- Code formatting
  - [include formatter](../tools/README.md#fixing-include-format) +  [clang-format](https://clang.llvm.org/docs/ClangFormat.html) ("clang-format" check)
  - [Ruff formatter](https://docs.astral.sh/ruff/formatter/) (Python)
- Code quality
  - [MegaLinter](https://megalinter.io/) (e.g. [cpplint](https://github.com/cpplint/cpplint), [Cppcheck](../tools/README.md#cppcheck), [Ruff linter](https://docs.astral.sh/ruff/linter/) (Python), [ShellCheck](https://www.shellcheck.net/) (Shell))
  - [O2 linter](../tools/o2linter.md)
  - [Clang-Tidy](../tools/README.md#clang-tidy) ("[build/O2Physics/code-check](../tools/README.md#running-with-o2physics-code-check)" check)
- PR properties
  - Labeler: Assigns [labels](https://github.com/AliceO2Group/O2Physics/labels) to the PR based on which parts of the repository were modified.
  - Title prefix checker: Verifies that the title of the PR has a valid prefix with tags corresponding to the labels. If a valid prefix is not found, it is created.

#### Policy on code analysis checks

- Issues reported by code analysis tools (linters) should be fixed on a best-effort basis.
- Errors reported by the linter checks do not block the PR merging.
- The final decision on the PR merging is taken by the code owners.

Checks flagged as "Required" must succeed before a PR can be merged.

The build checks run only on PRs marked as ready for review (i.e. not on draft PRs).

PRs from first-time contributors (who have not authored any commit in the repository yet) are subject to stricter security constraints:

- GitHub action approval via "[Approve workflows to run](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks)" is required to start the GitHub action checks.
- PR approval is required to start the build checks.

If a check fails, you can click on the name of the check to see more information about the errors in the log of the test.

If the clang-format check (or a formatter in MegaLinter) fails, an automatic PR with the formatting fixes is opened in your fork and a notification email is sent to you.
You have to merge this formatting PR to update your branch (and your opened PR).

```tip
_You do not have to format your (C++ and Python) code manually_.

- You can let your PR get formatted by the automatic formatting check.
- Or you can use [pre-commit hooks](../tools/README.md#pre-commit-hooks) to format your code automatically when you make a commit.
```

PRs are marked as stale after 30 days of no activity and closed 5 days later if still inactive.
(Events unrelated to the commit history (e.g. automatic comments from failed builds) can reset the timestamp which can prevent obsolete PRs from getting closed automatically.)

### Pull request review

The approvers (code owners) are listed in the
[CODEOWNERS](https://github.com/AliceO2Group/O2Physics/blob/master/CODEOWNERS)
file and are notified automatically by email when you open a PR for review.
If your PR touches several files with different groups of code owners, you need an approval from each group.

```note
As GitHub does not allow a code owner to approve their own PR, a workaround using a GitHub action is set up. In this case you have to
 ["Enable auto-merge"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
 and the alibuild user will approve for you. Note that if you need other approvals in addition to yours, they have to be given _before_ you enable auto-merge.
```

When you implement changes during the review, push them into your branch as additional separate commits with meaningful titles, on top of the existing commits.

- Do not amend, squash or rebase existing commits in the PR (unless asked to do so by the code owners)!
  You would have to force the push to update your branch which would overwrite the commit history, break the links between the code and the review comments and make the PR review more messy.
  - If you need to update your branch with the changes in the main branch while the PR is under review, use `git merge upstream/master` (instead of rebasing) to preserve the commit history.
- Do not mark someone else's review comments as resolved. It is up to the reviewer who made the comment to judge whether the comment has been addressed.
  If you think you have addressed the comment, say so in a reply (e.g. comment “Done” or give a thumb-up reaction).
- If you need more time to implement further changes in your PR,
[convert it to a draft](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#converting-a-pull-request-to-a-draft)
to avoid unnecessary compilation tests and mark it as ready for review again when you're done.

## Further tips for contributing

It is common practice to stay in touch with PAG coordinators and PWG conveners and report regularly in meetings about ongoing work.
This helps avoid duplication of efforts and makes the code writing experience and work smoother for everyone.
