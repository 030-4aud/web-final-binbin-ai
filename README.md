# 개봉일에 어떤 사건이?
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 : 영화 소개와 더불어 영화 개봉일을 기준으로 해당 일시에 전세계에서 어떤 사건사고가 발생하였는지 소개해주는 사이트 입니다.
- 만든 사람 : 박현빈(binbin-ai)
- 사이트 주소 : https://binbin-ai.github.io/web-final/
- 저장소 주소 : https://github.com/binbin-ai/web-final
- Velog 글 : https://velog.io/@binbin-ai2
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | API 요청으로 TMDB에서 현재 상영중인 영화 리스트를 가져와 포스터이미지와 함께 띄웁니다. 검색 기능과 정렬 기능, 찜 기능도 제공합니다.|
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | API 요청으로 KOBIS에서 어제 날짜 기준 박스오피스 리스트를 가져와 TMDB 포스터 이미지와 함께 띄웁니다. |
| 상세 | detail.html, detail.js, detail.css | 각 영화의 자세한 정보를 제공하는 페이지입니다. 보드 내부에있는 각 영화 카드를 클릭하여 접근할 수 있습니다. |
| 플러스원 | pages/binbin-ai/index.html, app.js, style.css | Article Search API를 사용해 어제 날짜 기준 기사, 사용자가 검색한 영화 개봉일 기준 기사, 사용자가 검색한 날짜 기준 기사를 보여줍니다. |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | TMDB | https://api.themoviedb.org/3/movie/now_playing?api_key=KEY&language=ko-KR | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | https://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=KEY&targetDt=YYYYMMDD | KOBIS_KEY | 박스오피스 |
| 플러스원 API | The New York Times | https://api.nytimes.com/svc/search/v2/articlesearch.json?begin_date=YYYYMMDD&end_date=YYYYMMDD&api-key=KEY | DATA_GO_KR_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | |
| 2 요청을 바꾸는 검색 | 완성 | |
| 3 정렬 2가지 | 완성 | |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | 완성 | |
| 5 찜과 찜 모두 지우기 | 완성 | |
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 | |
| 플러스원 페이지(키가 필요한 API) | 완성 | |

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| | |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| | | |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 :
- 고친 것 1개 :

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일 : 없음(강의 내용 및 교재를 바탕으로 완성)
