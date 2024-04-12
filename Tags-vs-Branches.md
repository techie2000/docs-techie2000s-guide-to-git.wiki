[Branches](./Branches) and [tags](./tags) serve different purposes and functionalities.

The below is a cut/paste of or re-write of https://www.golinuxcloud.com/git-tag-tutorial/

## tl/dr

Tags are like bookmarks, best for marking specific points in your project history.

Branches are like separate workspaces, best for isolated, ongoing, or collaborative development tasks.


|   | tag | branch |
| - | --- | ------ |
| Nature of the Reference | are static references to a specific point in your project history. They are generally used to capture a specific state of the repository, like a milestone or a version release. | are dynamic references used to manage different lines of development. They move forward as new commits are created. |
| Intended Use | are best suited for marking specific releases or versions. If you need to mark a point as a significant release or version, a tag is the appropriate choice. | are ideal for feature development, bug fixes, or any ongoing development task. They allow for isolated development and experimentation. |
| Duration of Need | are usually permanent markers, meant to stay in the repository’s history indefinitely to mark particular milestones. | are temporary and usually get merged back into the main codebase once the development or fixing task is complete. |
| Flexibility | are immutable, meaning once you create a tag, it generally points to the same commit permanently. | are mutable, and their pointers move ahead with each new commit, offering flexibility for ongoing development. |
| Collaboration | are not meant for collaboration or parallel development. They are fixed points in history. | encourage collaboration by allowing multiple developers to work on different tasks concurrently. |
