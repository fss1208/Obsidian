---
title: 옵시디언 데일리 노트로 시간 관리 일정 관리, 플래너, 다이어리
link: https://youtu.be/O5MR2eylAkI?si=nbXAGcFYwtO5CQ5I
channel: booktracing
minute: 21
date: 2024-10-24
tags:
  - 유튜브
  - 학습
  - obsidian
  - plugin
  - calendar
  - periodic
template: "[[YouTubeTemplate]]"
---
## 요약

### Calendar Plugin
#### 설치 및 설정
- 옵션 > 커뮤니티 플러그인 > Calendar > Genelar Settings
	- Start week on : Locale default (일요일) > 월요일
	- Show week number : OFF > ON

### Periodic Plugin
#### 설치 및 설정
- 설정 > 커뮤니티 플러그인 > Periodic > Dialy Notes : OFF > ON
	- Format : YYYY-MM-DD > YYYY-MM-DD-ddd
	- Daily Note Template : Templates/NoteDailyTemplete.md
	- Note Folder :  마크다운/달력/일별

### 폴더 및 템플릿 만들기

> [!info] 예제
> [링크](https://vo.la/yhRrA)

> [!example] Templete 작성 예제 (오늘 끝내야 할 일)
> ```tasks
> due on or before 2024-10-24
> filter by function !task.file.folder.includes("Templates")
> not done
> sort by priority
> ```

> [!example] Templete 작성 예제 (Tag Filtering)
> ```tasks
> tag include #예제 
> ```

> [!example] Templete 작성 예제 (오늘 끝내야 할 일)
> ```tasks
> is recurring
>  not done
>  has tags
> ```

> [!example] Templete 작성 예제 (언젠가 할 일)
> ```tasks
> no due date
> not done
> description regex does not match /^$/
> ```

> [!example] Templete 작성 예제 (오늘 완료한 일)
> ```tasks
> done today
> ```

## 상태
- [x] 시청 및 정리 완료 🛫 2024-10-24 ✅ 2024-10-24
