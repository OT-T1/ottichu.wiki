# v1
![image](uploads/ee79a1b8858bb89409114538600dc5e0/image.png)

## contents

전체 컨텐츠의 데이터를 모아놓은 테이블입니다.

- $`\textcolor{#FFC444}{\text{title (콘텐츠 제목)}}`$
- $`\textcolor{#FFC444}{\text{director (감독)}}`$
- summary (줄거리)
- country (국가)
- category (카테고리)   
ex) TV show, Movies등

## content_actor

컨텐츠와 actor의 관계를 연결하는 연결테이블입니다.

- $`\textcolor{#FFC444}{\text{id (AUTO\_INCREMENT)}}`$
- $`\textcolor{blue}{\text{title (콘텐츠 제목)}}`$
- $`\textcolor{blue}{\text{director (감독)}}`$
- $`\textcolor{blue}{\text{actor (배우)}}`$

## actors

actor를 모아놓은 테이블입니다.

- $`\textcolor{#FFC444}{\text{actor (배우)}}`$

## content_genres

content와 genre를 연결하는 연결테이블입니다.

- $`\textcolor{#FFC444}{\text{id (AUTO\_INCREMENT)}}`$
- $`\textcolor{blue}{\text{title (콘텐츠 제목)}}`$
- $`\textcolor{blue}{\text{director (감독)}}`$
- $`\textcolor{blue}{\text{genre (장르)}}`$   
ex) 액션, 코미디, 판타지, 다큐멘터리 등등.. (JustWatch기준)

## categories

category를 모아놓은 테이블입니다.

- $`\textcolor{#FFC444}{\text{genre (장르)}}`$   
ex) 액션, 코미디, 판타지, 다큐멘터리 등등.. (JustWatch기준)

## content_ott

content와 ott서비스를 연결하는 연결테이블입니다.

- $`\textcolor{#FFC444}{\text{id (AUTO\_INCREMENT)}}`$
- $`\textcolor{blue}{\text{title (콘텐츠 제목)}}`$
- $`\textcolor{blue}{\text{director (감독)}}`$
- $`\textcolor{blue}{\text{ott\_name (ott서비스 이름)}}`$

## ott_services

ott서비스의 종류를 나타내는 테이블입니다.

- $`\textcolor{#FFC444}{\text{ott\_name (ott서비스 이름)}}`$

## ott_infos

ott서비스의 정보를 나타내는 테이블입니다.

- $`\textcolor{#FFC444}{\text{id (AUTO INCREMENT)}}`$
- $`\textcolor{blue}{\text{ott\_name (ott서비스 이름)}}`$
- number_people (몇 명이서 구독할지)
- price (가격)
- quality (화질)