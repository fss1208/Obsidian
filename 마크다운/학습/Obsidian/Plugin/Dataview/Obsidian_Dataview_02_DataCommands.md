---
title: Data Commands (FROM, WHERE, SORT, GROUP BY, FLATTEN, LIMIT)
date: 2024-10-26
tags:
  - "#학습"
  - 개요
  - obsidian
  - plugin
  - dataview
  - query
  - type
reference: https://blacksmithgu.github.io/obsidian-dataview/queries/data-commands/
template: "[[DefaultTemplate]]"
---
## FROM
### Tags
>FROM \#tag
### Folders
> FROM "folder"
### Single Files
> FROM "path/to/file"
### Links
> FROM \[\[note\]\]
### ETC
- \#tag AND "folder"
- \[\[File\]\] OR -\#tag 

## WHERE
> LIST WHERE file.mtime >= date(today) - dur(1 say)
> LIST FROM \#test WHERE !completed AND file.ctime <= date(today) - dur(1 month)

## SORT
> SORT field1, field2 ... \[ASC/DESC\]

## GROUP BY
> GROUP BY field
> GROUP BY (computed_field) AS name

## FLATTEN
> FLATTEN field
> FLATTEN (computed_field) AS name

## LIMIT
> LIMIT 3