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
  - `rpstMovieNm`: 영화 제목
  - `theabNm`: 상영관명
  - `bgnTm`: 시작시간
  - `remnCnt`: 잔여좌석
  - `totCnt`: 전체좌석
  - `playSchdlNo`: 상영일정 번호
  - `posterPath`: 포스터 이미지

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
  - `ScreenNameKR`: 상영관 이름(ex) 1관, 5관)
  - `StartTime`: 시작 시간 (HHMM)
  - `EndTime`: 끝나는 시간 (HHMM)
  - `BookingSeatCount`: 남은 좌석 수
  - `TotalSeatCount`: 전체 좌석 수
  - `IsBookingYN`: 예매 가능 여부 ("Y"/"N")
  - `PlayDt`: 상영일자
  - `PosterURL`: 포스터 URL
  - `PosterURL`: 포스터 URL
