### 🎬 CGV

- **요청 URL**: `POST https://m.cgv.co.kr/Schedule/cont/ajaxMovieSchedule.aspx`
- **요청 방식**: `x-www-form-urlencoded`
- **파라미터**:
  - `theaterCd`: 영화관 코드 (예: 0010)
  - `playYMD`: 상영일자 (예: 20250508)

- **응답 형식**: HTML 내 `<ul class="timelist">` 이하의 `<a>` 태그 내부에 정보 포함됨
```html
<ul class="timelist">
  <li>
    <a href="javascript:popupSchedule('바이러스','2관 6층 (Laser)','17:50','121','123', '20040943', '', '20250508', '5', '002', '26', '03','01', '일반', '1750', 'NORMAL', '1938', '2D', '12세이상관람가', '일반', 'N', 'N', '01')" class="Btn_lightGrey">17:50</a>
  </li>
</ul>
```

---

### 🎬 Megabox

- **요청 URL**: `GET https://www.megabox.co.kr/on/oh/ohc/Brch/schedulePage.do`
- **파라미터**:
  - `brchNo`: 지점 코드
  - `masterType`, `playDate`, `repNationCd` 등 (상황에 따라)

- **데이터 구조**: JavaScript 내 JSON 포함된 `<script>` 안 객체 혹은 `data-` 속성 내 포함
- **중요 정보**:
<html>
<body>

필드명 | 설명 | 예시
-- | -- | --
areaCd, areaCdNm | 지역 코드 및 이름 | 35, 인천
brchNo, brchNm | 지점 번호 및 이름 | 4062, 송도(트리플스트리트)
playDe | 상영 날짜 (yyyyMMdd) | 20250430
viewDe | 상영 요일 및 날짜 (UI 표시용) | 04/30(수)
movieNm | 영화 제목 (한글) | 파과
movieEngNm | 영화 제목 (영문) | THE OLD WOMAN WITH THE KNIFE
movieNo | 영화 번호 (개별 상영용) | 25017101
rpstMovieNo | 대표 영화 번호 (여러 버전일 경우) | 25017100
movieStatCd, movieStatCdNm | 영화 상태 코드 / 명칭 | MSC01, 상영중
admisClassCdNm | 관람 등급 | 15세이상관람가
moviePlayTime | 영화 런타임 (분) | 122
playStartTime, playEndTime | 상영 시작 / 종료 시간 | 09:30, 11:42
theabExpoNm | 상영관 이름 | 3관 [Laser]
theabSeatCnt | 상영관 좌석 수 | 147
totSeatCnt, restSeatCnt | 총 좌석 / 남은 좌석 수 | 147, 141
bokdAbleAt | 예매 가능 여부 | Y (또는 N)
boxoRank | 박스오피스 순위 | 2
boxoBokdRt | 예매율 (%) | 14.8
moviePosterImg | 포스터 이미지 URL (상대경로) | /SharedImg/2025/...jpg
playKindNm | 상영 형태 | 2D
cttsTyDivCdNm | 콘텐츠 타입 | 일반콘텐츠
playTyCdNm | 상영 타입 (예: 자막/더빙) | 조조
eventProgrs | 이벤트 상태 | 상영후

---

### 🎬 롯데시네마

- **요청 URL**: `POST https://www.lottecinema.co.kr/LCWS/Ticketing/TicketingData.aspx`
- **요청 방식**: JSON
- **요청 파라미터 (x-www-form-urlencoded 내부 JSON)**:
```json
{
  "MethodName": "GetPlaySequence",
  "channelType": "HO",
  "osType": "Chrome",
  "osVersion": "Mozilla/5.0 (Windows NT 6.3; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36",
  "playDate": "2025-05-08",
  "cinemaID": "1|1|1013",   // 지역 코드 (예: 건대입구점)
  "representationMovieCode": ""
}
```

- **응답 형식**: JSON
- **중요 필드**:
  - `MovieNameKR`: 영화 제목
  - `CinemaNameKR`: 영화관 위치 지역
  - `ScreenFloor`: 상영관 층수 (예: 8층)
  - `ScreenNameKR`: 상영관 이름(ex) 1관, 5관)
  - `StartTime`: 시작 시간 (HHMM)
  - `EndTime`: 끝나는 시간 (HHMM)
  - `BookingSeatCount`: 남은 좌석 수
  - `TotalSeatCount`: 전체 좌석 수
  - `IsBookingYN`: 예매 가능 여부 ("Y"/"N")
  - `PlayDt`: 상영일자
  - `PosterURL`: 포스터 URL
  - `ViewGradeNameKR`: 관람 등급 (예: 15)
  - `FilmNameKR`: 필름 종류 (예: 2D)
  - `ScreenDivisionNameKR`: 상영관 구분 (예: 일반)
  - `WarnigTime`: 입장 마감까지 남은 시간(분)


