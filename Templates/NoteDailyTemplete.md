---
date_daily: <% tp.date.now("YYYY-MM-DD") %>
emotion: 
tags:
  - note
  - daily
templete: "[[NoteDailyTemplete]]"
---
## 이력
| 시작  | 종료  | 장소  | 내용  |
| --- | --- | --- | --- |
|     |     |     | 기상  |
```dataview
LIST title
WHERE date = date("<% tp.date.now("YYYY-MM-DD") %>")
```

##  할일
```tasks
not done
has due date
filter by function !task.file.folder.includes("Templates")
tag do not include #제외
sort by due
```

## 일정
```tasks
not done
has scheduled date
```

## 완료
```tasks
done <% tp.date.now("YYYY-MM-DD") %>
```
