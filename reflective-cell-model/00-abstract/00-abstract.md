# Abstract

## Current world

A program is one thing, where it lives is another, and what manages it is a third. Code sits in files, runs in processes, and is held together by schedulers, configs and deploys.

## Problem

- **Programs can't see each other.** Each is a black box to the next one.
- **Changing a system happens outside it.** You leave the program, edit files, deploy, come back.
- **The manager is special.** What starts and arranges programs is not a program like the rest.

The interaction model gives one language for what a program does. It describes one program at a time. It says nothing about where programs live, or how they find and change each other.

## Solution

Put programs in a tree, and make the tree something programs can reach.

Then a program can find, add, change and remove other programs, itself included, the way it touches anything else: through Refs. What manages the programs is one of them.

Each place in the tree is a Cell. Cells hold Cells, run Cells and change Cells, so one small thing is enough to build the whole system.

Documents went this way before: a page became a tree that code can read and change. This is the same move for programs.
