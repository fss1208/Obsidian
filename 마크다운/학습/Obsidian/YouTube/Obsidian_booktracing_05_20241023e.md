---
title: 옵시디언 Tasks 플러그인으로 스마트한 할 일 관리하기, 투두리스트, GTD
link: https://youtu.be/Qok3EljgmbA?si=tELapB3cFFR3lFpl
channel: booktracing
minute: 12
date: 2024-10-23
tags:
  - 유튜브
  - 학습
  - obsidian
  - plugin
  - tasks
template: "[[YouTubeTemplate]]"
---
# Tasks (Plugin)

##  Filter
### 완료되지 않은 일
- not done
### 완료된 일
- has done date
- no done date
- done (on|befor|after) \<date>|\<data range>
### 정렬
- sort by priority
- sort by due
- sort by start
- sort by scheduled
- sort by done
- sort by description
- sort by path
- sort by recurring
- sort by tag
### 숨김
- hide start date
- hide due date
- hide edit button
- hide backlink
### 마감 기한
- due 2023-12-25
- due before yesterday
- due today
- due after 3 days ago
- due in this week
- due after this month
- due or or before next year
- due in 2023-Www(ww에는 주, 2자리 숫자)
- due in 2023-10 (10월)
- due (before|after|in) \<data range>
### priority
- priority is (above|below|not) (lowest|low|none|medium|high|highest)
## Custom filter
### 비어있는 필드
#### 비어있는 작업 찾기
description regex matches /^$/
#### 비어있는 작업 제외하기
description regex does not match /^$/
### 폴더 필터링
#### 현재의 폴더에 들어있는 할 일
folder includes {{query.file.folder}}
#### 폴더를 포함
filter by function task.file.folder.includes("폴더 이름")

## 상태
- [x] 시청 및 정리 완료 🛫 2024-10-23 ✅ 2024-10-23