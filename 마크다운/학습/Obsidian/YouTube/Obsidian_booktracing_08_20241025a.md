---
title: 데이터뷰 플러그인 사용법 쉬운 설명, 옵시디언 Dataview
link: https://youtu.be/Iv7wCJArqPI?si=brZtl2Qh8UpFGdWG
channel: booktracing
minute: 26
date: 2024-10-25
tags:
  - 유튜브
  - 학습
  - obsidian
  - plugin
  - dataview
  - sotable
template: "[[YouTubeTemplate]]"
---
## 요약
### Dataview Plugin
#### 설치 및 설정
- Enable JavaScrip Queries : OFF > ON
- Enable Inline JavaScript Queries
### Dataview Query Laguage (DQL)
#### TABLE
> [!exsamlpe]
> TABLE without id
> 	title as " 제목",
> 	\("![|100](" + image_url + "" as "표지",
> 	author[0] as "저자",
> 	tags[1] as "태그",
> FROM "독서/인문학" OR "리뷰"
> FROM #경영 AND #개발 
> 	WHERE
> 		total_page > 300
> 		contains(author, "김성호")
> 		contains(author, "성호")
> 		finish_read_date > date(2023-10)
> 		finish_read_date > date(2023-10-31)
> 		finish_read_date > date(2023-10) AND complete = "X" > 300
> SORT total_page, author[0] DESC
> LIMIT 5

> [!example] GROUP BY
> TABLE without id
> 	rows.title as " 제목",
>	rows.author as "저자",
> 	rows.tags as "태그",
> FROM "독서/인문학" OR "리뷰"
> GROUP BY dateformat(finish_read_date, "yyyy") // 연도별 그룹화

> [!example] FLATTEN
> TABLE without id
>	author as "저자",
> 	tags as "태그",
> FROM "독서/인문학" OR "리뷰"
> FLATTEN tags

#### LIST
> [!example] LIST
> LIST stars
> FROM "독서"
> SORT date

- key::value

#### INLINE DQL

> [!example] 
> \`=dateformat(this.file.cday, "yyyy-MM-dd")\` // 파일생성일자 형식 변경
> \`=this.file.name\` // 파일명 표시
> \`=date(today) - date("2024-01-01") + dur(1 day)\` // 올해 몇일이 지난는지 계산

### Sortable Plugin
- 이 플러그인을 설치하면 TABLE의 컬럼을 마우스 클릭으로 정렬시킬 수 있다.

## 상태
- [x] 시청 및 정리 완료 🛫 2024-10-25 ✅ 2024-10-25
