---
name: purpose-md
description: Keep code where it belongs with a PURPOSE.md in each module folder. Use before adding, moving or changing code in a folder (read its PURPOSE.md and its parents' first), when adding, moving or removing files or folders (update the PURPOSE.md in the same change), and when asked to write a PURPOSE.md for a folder that has none.
---

# PURPOSE.md

A folder is the scope of one concept in the product. Its `PURPOSE.md` says
what that concept is, what it is responsible for, and what lives elsewhere.
A folder with only a few files may leave it out.

## Before you write code in a folder

1. Read the folder's `PURPOSE.md`, then its parents', up to the source root.
2. Decide whether the code you are about to write belongs here. It belongs
   when it fits one of the listed responsibilities.
3. If it fits none, look under **Not here** and in the parents for where it
   does belong, and write it there. If it belongs nowhere yet, say so before
   creating a new folder or responsibility.

Reach into another folder only through the files its **Entry** lists.

## The format

```md
# Purpose

<One sentence, no "and". Name a product concept.>

## Responsibilities

- <child> — <what it owns>

## Not here

- <related logic> — <where it lives>

## Entry

<the files other folders import>
```

- **Purpose**: one sentence, at the folder's own level of abstraction. A big
  folder can stay general; a small, niche one names exactly what it does.
- **Responsibilities**: every child, file or subfolder, under exactly one
  line. Several files may share a line. Describe what a reader needs to place
  code here, not everything each child does.
- **Not here**: the two or three neighbours most likely to be confused with
  this folder, and where they live. It is not a list of everything excluded.
- **Entry**: the files other folders may import.

## Checks

1. The purpose covers every responsibility. If it needs "and", the folder
   holds two concepts: split it.
2. Each responsibility has one owner. Two folders claiming it is duplicated
   knowledge: point one at the other, or merge them.
3. Every child fits a responsibility. One that fits none is misplaced, dead,
   or a responsibility nobody wrote down. Say which.
4. Too many responsibilities to take in at a glance, or several files sharing
   a name prefix: group them into a subfolder with its own `PURPOSE.md`.

A child has its own purpose one level down. Responsibility is always counted
at the folder's own level, so a parent lists a subfolder as one line, and the
subfolder's own purpose is that line, zoomed in.

## Keep it true

Update the `PURPOSE.md` in the same change that adds, moves or removes a
child. Move folders in their own change, with no behaviour change mixed in.

## Writing one for a folder that has none

1. List the folder's children and read enough of each to say what it owns.
2. Read the parent's `PURPOSE.md` so the new purpose fits inside its line.
3. Write the purpose sentence first. If it will not fit in one sentence
   without "and", report that the folder holds two concepts instead of
   forcing it.
4. Place every child under one responsibility. List the children that fit
   none, with your guess (misplaced, dead, or unwritten), and leave the code
   where it is: moving it is a separate change.
5. Fill **Not here** from the neighbours the folder's imports and importers
   show, and **Entry** from what other folders actually import.
6. Add the folder's line to the parent's `PURPOSE.md` if it is missing.
