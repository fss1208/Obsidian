---
title: Query Types (TABLE, LIST, TASK, CALENDAR)
date: 2024-10-26
tags:
  - "#학습"
  - 개요
  - obsidian
  - plugin
  - dataview
  - query
  - type
reference: https://blacksmithgu.github.io/obsidian-dataview/queries/query-types/
template: "[[DefaultTemplate]]"
---
## TABLE
> [!example]
> \`\`\`dataview
> TABLE
> 	dateformat(date, "yyyy-MM-dd") as "작성일자",
> 	title as "제목",
> 	minute as "길이(분)"
> FROM "마크다운/학습/Obsidian/YouTube"
> WHERE
> 	channel = "booktracing"
> SORT date, this.file.name
\`\`\`
```dataview
TABLE
	dateformat(date, "yyyy-MM-dd") as "작성일자",
	title as "제목",
	minute as "길이(분)"
FROM "마크다운/학습/Obsidian/YouTube"
WHERE
	channel = "booktracing"
SORT date, this.file.name
```

## LIST
> [!example]
> \`\`\`dataview
LIST title
FROM "마크다운/학습/Obsidian/YouTube"
WHERE channel = "booktracing"
SORT date, this.file.name
\`\`\`
```dataview
LIST title
FROM "마크다운/학습/Obsidian/YouTube"
WHERE channel = "booktracing"
SORT date, this.file.name
```

## TASK
> [!example]
> \`\`\`dataview
TASK
WHERE !completed AND contains(tags,"#제외")
\`\`\`
```dataview
TASK
WHERE !completed AND contains(tags,"#제외")
```

## CALENDAR
> [!example]
> \`\`\`dataview
CALENDAR date
WHERE typeof(date) = "date"
\`\`\`
```dataview
CALENDAR date
WHERE typeof(date) = "date"
```
