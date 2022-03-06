# Assignment: Project Repository Setup

Worked on git version control. Researches were made on effective use of git commands and github. Learned what the Commit is and how it is done. The branch logic required for version control has been learned. Merge request and which versions to use were studied.

Git systems are used for version control. In these systems, unlimited versions are created and the necessary versions are added to the main versions by merging them. Thanks to version control with Git, software works are kept up-to-date and followed. The commit made with the issue number opened for an issue created as an example is automatically tagged with the branch, and looking back, it is possible to track how and when the error was fixed. It is the most authoritative tool used to keep version control effective and up to date. Versions are usually followed by branches.

## Branches

Three basic branches are created for git use in any project. These are Staging, master and development.

Master Branch; It is the branch where the field approved version is updated and merged less frequently. There should not be a commit authority, only the branches where the errors from staging or the field are quickly hot fixed should be merged.

Staging Branch; Medium frequently updated branch with test-ready and new release features. There is no commit authority, it is usually used by merging from development. In most appropriate uses, the Staging Branch is connected via a pipeline to a build tool such as jenkins. It is considered appropriate to develop a version automatically in every new merge.

Development Branch; The branch where the solutions of the created issues and the enhancements of new features are frequently added. It has the authority to commit and merge and it is the branch where all kinds of developments are added and used only to follow the developments.

