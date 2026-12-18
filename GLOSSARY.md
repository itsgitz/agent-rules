# Agent Rules

These terms define the checkouts, branches, and threads that the agent rules use. They name the objects that the worktree and T3 handoff rules refer to.

## Language

**Thread**:
One agent conversation in a harness. A thread has at most one thread worktree.
_Avoid_: Chat

**Project checkout**:
The main clone of a repository, owned by the user. T3 calls it the project root.
_Avoid_: Original checkout, shared checkout, main checkout

**Thread worktree**:
A linked worktree that belongs to one thread.
_Avoid_: Workspace

**Thread branch**:
The branch in a thread worktree. It starts from the latest default branch.

**Handoff**:
The move of a T3 thread from the project checkout into a new thread worktree.
