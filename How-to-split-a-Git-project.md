How to split a Git project while keeping the history.

Suppose we have a project A. We want to split project A into 2 projects -- B and C.

1. Create an empty project B with no history in it.
2. In the existing project, project A, add a remote which is the empty project B.
3. Push the existing project to the new remote. Now project B has a copy of project A including its history.
4. In project B, remove the parts that are not B.
5. Repeat steps 1 - 4 for project C.