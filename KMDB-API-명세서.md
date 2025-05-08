## 요청 URL
http://api.koreafilm.or.kr/openapi-data2/wisenut/search_api/search_json2.jsp

예시) http://api.koreafilm.or.kr/openapi-data2/wisenut/search_api/search_xml2.jsp?collection=kmdb_new2&detail=N&director=%EB%B0%95%EC%B0%AC%EC%9A%B1&ServiceKey=인증키값

## 응답 요청 파라미터

이름 | 타입 | 필수 | 설명 | 예시
-- | -- | -- | -- | --
ServiceKey | STRING | ✅ | API 서비스 인증키 | YOUR_API_KEY
listCount | INTEGER | ❌ | 결과 수 (최대 500) | 10
startCount | INTEGER | ❌ | 시작 위치 (0부터 시작) | 0
collection | STRING | ❌ | 검색 대상 컬렉션 (고정값 kmdb_new) | kmdb_new
query | STRING | ❌ | 검색어(찾고자 하는   영화의 제목, 감독, 배우, 키워드 등을 문자열로 입력)   전체 통합검색을 수행할 때의 중심 키워드 | 서편제
detail | STRING | ❌ | 상세정보 포함 여부 (Y/N) | Y
sort | STRING | ❌ | 정렬 방식   예: title,1 (오름차순), prodYear,0 (내림차순) | RANK
createDts | STRING | ❌ | 제작년도 시작 (YYYY) | 2000
createDte | STRING | ❌ | 제작년도 종료 (YYYY) | 2020
releaseDts | STRING | ❌ | 개봉일 시작 (YYYYMMDD) | 20000101
releaseDte | STRING | ❌ | 개봉일 종료 (YYYYMMDD) | 20201231
nation | STRING | ❌ | 국가명 | 대한민국
company | STRING | ❌ | 제작사명 | CJ ENM
genre | STRING | ❌ | 장르명 | 액션
ratedYn | STRING | ❌ | 심의 여부 (y/n) | Y
use | STRING | ❌ | 용도 구분 | 극장용
movieId | STRING | ❌ | 등록 ID | K
movieSeq | STRING | ❌ | 등록 SEQ | 04629
type | STRING | ❌ | 유형명 | 극영화
title | STRING | ❌ | 영화명 | 괴물
director | STRING | ❌ | 감독명 | 봉준호# 
actor | STRING | ❌ | 배우명 | 송강호
staff | STRING | ❌ | 스태프명 | 최우식
keyword | STRING | ❌ | 키워드 | 심해
plot | STRING | ❌ | 줄거리 검색어 | 괴물

##  영화 정보 필드 설명

| 필드명 | 설명 |
|--------|------|
| `movieId`, `movieSeq` | 고유 식별자 |
| `title`, `titleEng`, `titleOrg` | 영화 제목 (한글/영문/원제) |
| `directorNm` | 감독명 |
| `actorNm` | 배우명 |
| `nation`, `company`, `prodYear` | 제작국가, 제작사, 제작년도 |
| `genre`, `type`, `use` | 장르, 유형, 용도 |
| `rating`, `ratingGrade`, `ratedYn` | 관람 등급, 심의 여부 |
| `runtime`, `releaseDate`, `plot` | 상영시간, 개봉일, 줄거리 |
| `posterUrl`, `stillUrl` | 이미지 URL (구분자: `|`) |
| `kmdbUrl` | 상세 페이지 URL |
| `vodUrl` | 예고편 영상 URL |

---

### 📦 예시 JSON

#### 🎬 감독 정보
```json
"directors": {
  "director": [
    {
      "directorNm": "황병국",
      "directorEnNm": "Hwang Byeong-gug",
      "directorId": "00022729"
    }
  ]
}
```

#### 🎭 배우 정보
```json
"actors": {
  "actor": [
    {
      "actorNm": "강하늘",
      "actorEnNm": "Kim Ha-neul",
      "actorId": "00154359"
    },
    {
      "actorNm": "유해진",
      "actorEnNm": "Yoo Hae-jin",
      "actorId": "00013060"
    }
  ]
}
```

#### 🌍 제작국가, 제작사, 제작년도
```json
"nation": "대한민국",
"company": "하이브미디어코프",
"prodYear": "2025"
```

#### 🧬 장르, 유형, 용도
```json
"genre": "드라마,액션,범죄",
"type": "극영화",
"use": "극장용"
```

#### 🔞 관람 등급 및 심의 정보
```json
"ratings": {
  "rating": [
    {
      "ratingMain": "Y",
      "ratingDate": "20250325",
      "ratingNo": "2025-MF00728",
      "ratingGrade": "청소년 관람불가",
      "releaseDate": "20250416",
      "runtime": "123"
    }
  ]
}
```

#### ⏱️ 상영시간, 개봉일, 줄거리
```json
"runtime": "123",
"plots": {
  "plot": [
    {
      "plotLang": "한국어",
      "plotText": "대한민국 마약 수사의 뒷거래..."
    }
  ]
}
```

#### 🖼️ 포스터 및 스틸 이미지 URL
```json
"posters": "http://...tn_DPK023690.jpg|http://...tn_DPK023722.jpg",
"stlls": "http://...tn_DST880497.jpg|http://...tn_DST883156.jpg"
```

#### 🔗 상세 페이지 URL
```json
"kmdbUrl": "https://www.kmdb.or.kr/db/kor/detail/movie/K/123456"
```

#### 📹 예고편 영상
```json
"vods": {
  "vod": [
    {
      "vodClass": "야당",
      "vodUrl": "https://example.com/trailer1"
    },
    {
      "vodClass": "홍보",
      "vodUrl": "https://example.com/trailer2"
    }
  ]
}
```

## 실제 응답 예시

```json
{
  "Query": "",
  "KMAQuery": "야당",
  "TotalCount": 1,
  "Data": [
    {
      "CollName": "kmdb_new2",
      "TotalCount": 1,
      "Count": 1,
      "Result": [
        {
          "DOCID": "K36547",
          "movieId": "K",
          "movieSeq": "36547",
          "title": "야당",
          "titleEng": "Yadang: The Snitch",
          "titleOrg": "",
          "titleEtc": "야당^야당^Yadang: The Snitch",
          "prodYear": "2024",
          "directors": {
            "director": [
              {
                "directorNm": "황병국",
                "directorEnNm": "Hwang Byeong-gug",
                "directorId": "00022729"
              }
            ]
          },
          "actors": {
            "actor": [
              {
                "actorNm": "강하늘",
                "actorEnNm": "Kim Ha-neul",
                "actorId": "00154359"
              },
              {
                "actorNm": "유해진",
                "actorEnNm": "Yoo Hae-jin",
                "actorId": "00013060"
              },
              {
                "actorNm": "박해준",
                "actorEnNm": "PARK Hae-joon",
                "actorId": "00010153"
              },
              {
                "actorNm": "류경수",
                "actorEnNm": "Ryu Gyeong-su",
                "actorId": "00178579"
              }
            ]
          }
        }
      ]
    }
  ]
}
```

