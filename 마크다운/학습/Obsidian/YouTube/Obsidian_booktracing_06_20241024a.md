---
title: Templater 플러그인 명령어 사용 방법, 옵시디언 템플릿
link: https://youtu.be/17tThWhNNGw?si=sNCdXk7kvSSBHvJV
channel: booktracing
minute: 15
date: 2024-10-24
tags:
  - 유튜브
  - 학습
  - obsidian
  - templater
  - plugin
  - tp
  - file
  - date
  - system
  - slice
template: "[[YouTubeTemplate]]"
---
## 요약
### Templater Plugin 1st
#### 설치
- 설정 > 옵션 > 커뮤니티 플러그인 > 탐색 > Templater
#### 설정
- 설정 > 커뮤니티 플러그인 > Templater > Genernal Settings > Template folder location : "Templates"

> [!example] 'tp.file'
> <% tp.file.creation_date("YYYY-MM-DD HH:mm") %> : 2024-10-24 16:12
> <% tp.file.creation_date("YYYY년 MM월 DD일 a H시 m분") %> : 2024년 10월 24일 오후 16시 12분
> <% tp.file.title %> : Obsidian_youtube_booktracing_06_20241024a
> <% tp.file.title.slice(2) %> : sidian_youtube_booktracing_06_20241024a
> <% tp.file.title.slice(0,2) %> : Ob
> <% tp.file.folder() %> : Obsidian
> <% tp.file.path() %>: C:\김성호\Obsidian/마크다운/학습/Obsidian/Obsidian_youtube_booktracing_06_20241024a.md

> [!example] 'tp.date'
> <% tp.date.now("YYYY-MM-DD") %>
> <% tp.date.tomorrow("YYYY-MM-DD") %>
> <% tp.date.yesterday("YYYY-MM-DD") %>
> 월<% tp.date.weekday("YYYY-MM-DD",0) %>
> 화<% tp.date.weekday("YYYY-MM-DD",1) %>
> 수<% tp.date.weekday("YYYY-MM-DD",2) %>
> 목<% tp.date.weekday("YYYY-MM-DD",3) %>
> 금<% tp.date.weekday("YYYY-MM-DD",4) %>
> 토<% tp.date.weekday("YYYY-MM-DD",5) %>
> 일<% tp.date.weekday("YYYY-MM-DD",6) %>

> [!example] 'tp,system'
> <% tp.system.clipboard() %>
> <% tp.system.suggester(["item1","item2"],["A","B"]) %>
> <% tp.system.prompt("오늘의 기분은?", "") %>

## 상태
- [x] 시청 및 정리 완료 🛫 2024-10-24 ✅ 2024-10-24
