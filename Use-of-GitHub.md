# Use of GitHub

## Issues
### Task
//TODO
### User Story
//TODO

## Sprint Board
### Different boards in one board
There are different boards in our sprint board. This is accomplished with some filters.
 - **Overview**, all tasks, issues, user stories, etc. are visible on this board.
 - **Personal Board**, only tasks for the current user are visible.
 - **Active Sprint (ends dd.mm.yyyy)**, current sprint, the filter needs to be changed per sprint. Milestone 'Sprint 1' for instance.
 - **Past Sprints**, the filter needs to be changed accordingly for all sprints that are in the past. 

## Name convention branches
Every new branch has to start with what it's supposed to fix/do. For instance, bug, fix, or feature.

 - main, is the _main_ branch in our repo. It's forked from [SUE](https://github.com/suecodelabs/cnfuzz)
   - This branch is protected, changed can't be merged without review.
 - development, this branch is our _local_ main branch for this school project.
 - feature_X, this branch means there's a new feature coming.
 - fix_#(_issueNumber_), this branch fixes a particular issue, tracked [here](https://github.com/WhatTheFuzz-Fontys/cnfuzz/issues).