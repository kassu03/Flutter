#  VocaLytics

> 내 목소리의 음높이를 목표 음과 비교하고, 연습 기록을 날짜별로 확인하는 보컬 연습 앱입니다.

**학번** 2025136075　|　**이름** 김현중

##  주요 기능

- 옥타브와 목표 음 선택
- 마이크 입력을 이용한 실시간 음높이 그래프와 목표 범위 안내
- 연습 시간 및 목표 음 유지율 확인
- 캘린더에서 날짜별 연습 횟수와 기록 조회

## 사용 기술

Flutter · Dart · `pitch_detector_dart` · `record`

##  실행하기

```bash
flutter pub get
flutter run
```

마이크를 사용하는 연습 기능은 Android 기기에서 실행하고 마이크 권한을 허용해 주세요.

## 날짜 선택 화면 테스트

```bash
flutter test test/records_screen_test.dart --reporter expanded
```

이 테스트는 기록이 있는 날짜에서 빈 날짜를 선택했을 때, 이전 기록이 사라지고 0회·0초와 빈 상태 안내가 표시되는지 확인합니다.
