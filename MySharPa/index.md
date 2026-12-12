---
layout: default
title: MySherPa - 개인정보처리방침 / Privacy Policy
---

# MySherPa 개인정보처리방침

시행일: 2026년 12월 12일

MySherPa(이하 "앱")는 여행 일정, 장소, 사진, PDF, 메모 같은 여행 정보를 **사용자의 iPhone·Android 휴대폰 안에만** 저장하는 여행 플래너예요. iOS 앱과 Android 앱에 같은 방침을 적용하고, 다른 부분은 따로 적었어요. 회원가입이나 로그인이 없고, 개발자가 운영하는 서버도 없어요. 이 방침은 앱을 쓰는 동안 어떤 정보가 어디에서 처리되는지 알려 드려요.

## 1. 기기 안에만 저장하는 정보

여행 이름·기간, 장소(이름·주소·좌표), 태그, 메모, 사용자가 고른 사진과 PDF는 모두 기기 안의 앱 저장 공간에만 저장돼요. 개발자는 이 정보를 받거나 볼 수 없어요.

- **사진:** 사진 보관함은 사용자가 사진을 고를 때만 접근하고, 고른 사진은 앱 저장 공간에 복사돼요. (Android: 사진 권한을 요청하지 않고, Android 사진 선택 도구에서 고른 사진만 받아요)
- **PDF:** 파일 앱(Android: 파일 선택 화면)에서 사용자가 고른 PDF만 앱 저장 공간에 복사해요.
- **위치:** 앱은 기기의 위치 정보(GPS)를 요청하지도, 수집하지도 않아요. 장소의 좌표는 사용자가 검색하거나 지도에서 고른 곳의 좌표예요.
- **삭제:** 앱에서 여행·장소·자료를 지우면 해당 정보와 파일이 기기에서 삭제돼요. 앱을 삭제하면 모든 정보가 함께 지워져요. iCloud 같은 외부 백업이나 동기화는 하지 않아요. 다만 iPhone 자체 백업에는 다른 앱처럼 앱 데이터가 포함될 수 있어요. Android 앱은 Google 백업·기기 이전에 앱 데이터를 포함하지 않아요.
- **여행자 정보(여권·주소·연락처):** 여행자 정보는 이 iPhone 키체인에만 암호화되어 저장되고, iPhone 백업·iCloud에 포함되지 않으며, 개발자에게 전송되지 않아요. 열 때마다 Face ID(또는 Touch ID·기기 암호)로 본인 확인을 해요. 주민등록번호는 받지 않아요. 지우는 방법: 여행자 정보 화면의 [모두 지우기], iPhone 기기 암호 끄기. 앱을 삭제한 뒤 다시 설치하면 남은 정보를 처음 실행할 때 지워요.
  - **Android:** 여행자 정보는 이 휴대폰의 Android Keystore 키로 암호화되어 앱 안에만 저장되고, 백업에 포함되지 않으며, 개발자에게 전송되지 않아요. 열 때마다 지문 등 보안 등급이 높은 생체 인증 또는 화면 잠금(PIN·패턴·비밀번호)으로 본인 확인을 해요. 여행자 정보 화면은 최근 앱 미리보기·스크린샷·화면 녹화에 내용이 찍히지 않아요. 지우는 방법: [모두 지우기], 화면 잠금 끄기, 앱 삭제(앱을 지우면 바로 함께 지워져요).
- **카메라:** 여권 아래 두 줄을 읽어 여행자 정보를 채울 때만 카메라를 써요. 읽기는 기기 안에서 하고, 카메라 화면과 여권 사진은 저장하지 않아요. [사진에서 읽기]로 고른 사진도 읽은 뒤 저장하지 않아요.

## 2. 앱 기능을 위해 외부로 보내는 정보

아래 기능을 쓸 때는 기기가 해당 서비스와 직접 통신해요. 개발자는 이 통신 내용을 받지 않아요.

| 기능 | 서비스 | 보내는 정보 |
|------|--------|-------------|
| 장소 검색 | iOS: Apple 지도(MapKit) · Android: 기기의 위치 검색 서비스(Google) | 입력한 검색어, 검색 범위 |
| 지도 화면 | Google 지도 SDK | 지도 타일 요청(보고 있는 지역), IP 주소 등 기기 정보 |
| 길 안내 | Apple 지도·Google 지도 앱 (Android: Google 지도 또는 사용자가 고른 지도 앱) | 사용자가 길 안내를 누른 장소의 좌표 |
| Google 목록 가져오기 (링크) | Google 지도 | 붙여 넣은 공유 목록의 ID, 앱 언어 |
| Google 목록 가져오기 (CSV 파일) | iOS: Apple 지도(MapKit) · Android: 기기의 위치 검색 서비스(Google) | 파일 속 장소 이름, 입력한 도시 이름 (위치 찾기용). 파일 자체는 보내지 않아요 |

각 서비스의 처리는 해당 회사의 개인정보처리방침을 따라요. ([Apple](https://www.apple.com/legal/privacy/) · [Google](https://policies.google.com/privacy))

## 3. 자동으로 수집되는 정보 (분석·오류·광고)

앱 개선과 무료 제공(광고)을 위해 Google의 도구를 써요. 여행 이름, 장소, 메모, 사진, PDF의 **내용은 보내지 않아요.**

| 목적 | 도구 | 수집 항목 |
|------|------|-----------|
| 이용 통계 | Firebase Analytics | 앱 사용 이벤트 4가지(여행 만들기, 장소 추가, 방문 체크, 자료 추가 — 자료는 종류만), 앱 설치 단위로 앱이 만든 임의 ID, 기기 종류, OS 버전, 국가·언어 등 기기 정보, 앱 사용 시간 |
| 오류 분석 | Firebase Crashlytics | 앱이 비정상 종료될 때의 오류 기록, 기기 종류, OS 버전 |
| 광고 | Google AdMob (홈 화면 하단·일정 목록 맨 끝 배너) | 광고 표시·클릭 기록, 기기 정보, IP 주소로 추정한 대략적 위치 |

- **광고 추적을 하지 않아요.** 앱은 "앱 추적 투명성(ATT)" 권한을 요청하지 않아서, 광고 식별자(IDFA)를 쓰지 않아요. Android 앱도 광고 ID를 쓰지 않아요(광고 ID 권한을 넣지 않음). 다른 회사의 앱·웹사이트 정보와 연결해 사용자를 추적하는 데 쓰지 않아요.
- 이 정보로 개발자가 사용자 개인을 알아볼 수는 없어요.

## 4. 보유 기간과 파기

- **기기 안의 정보:** 사용자가 지우거나 앱을 삭제할 때까지 보관해요.
- **Firebase Analytics:** 14개월 동안 보관한 뒤 자동으로 삭제돼요.
- **Firebase Crashlytics:** 오류 기록은 90일 동안 보관한 뒤 자동으로 삭제돼요.
- **AdMob:** Google의 정책에 따라 보관돼요.
- **문의 메일:** 답변을 마친 날부터 1년 동안 보관한 뒤 지워요.

## 5. 제3자 제공과 처리 위탁, 국외 이전

개발자는 개인정보를 판매하거나 제3자에게 제공하지 않아요. 3장의 분석·오류·광고 기능은 아래 회사가 처리하고, 정보는 해외(미국 등)의 서버에 저장될 수 있어요.

| 받는 자 | 이전 국가 | 항목 | 목적 | 보유 기간 |
|---------|-----------|------|------|-----------|
| Google LLC (Firebase, AdMob) | 미국 등 Google 데이터센터 소재국 | 3장의 수집 항목 | 이용 통계, 오류 분석, 광고 표시 | 4장과 같음 |

정보는 앱을 쓰는 동안 인터넷을 통해 수시로 전송돼요. 이전을 원하지 않으시면 앱 사용을 중단하고 앱을 삭제해 주세요. 이미 전송된 분석 정보의 삭제가 필요하면 아래 문의처로 연락해 주세요.

## 6. 이용자의 권리

언제든 앱 안에서 정보를 확인·수정·삭제할 수 있어요. 앱을 삭제하면 기기 안의 모든 정보가 지워져요. 3장에서 수집한 정보에 대해 열람·삭제·처리 정지를 원하시면 아래 문의처로 연락해 주세요. 지체 없이 처리해 드릴게요.

## 7. 아동의 개인정보

앱은 만 14세 미만 아동을 대상으로 하지 않으며, 아동의 개인정보를 알고서 수집하지 않아요.

## 8. 안전성 확보 조치

여행 정보는 iOS·Android가 앱마다 분리해 보호하는 저장 공간에 저장돼요. 외부 서비스와의 통신은 암호화(HTTPS)로 이루어져요.

## 9. 개인정보 보호책임자와 문의

- 개인정보 보호책임자: kimveloper
- 이메일: kim.veloper@gmail.com

앱의 홈 ••• → **문의하기**를 누르면 기기의 메일 앱이 열려요. 보내 주신 메일의 주소와 내용, 본문 아래에 미리 넣어 두는 앱 버전·OS 버전(iOS·Android)·기기 모델(보내기 전에 지울 수 있어요)은 답변에만 쓰고, 4장의 기간이 지나면 지워요.

개인정보 침해 신고·상담은 아래 기관에도 할 수 있어요.
- 개인정보침해신고센터: privacy.kisa.or.kr / 국번 없이 118
- 개인정보분쟁조정위원회: www.kopico.go.kr / 1833-6972

## 10. 방침의 변경

이 방침이 바뀌면 이 페이지에 바뀐 내용과 시행일을 알려 드려요.

---

# MySherPa Privacy Policy

Effective date: December 12, 2026

MySherPa ("the app") is a trip planner that stores your trip information — plans, places, photos, PDFs and notes — **only on your iPhone or Android phone**. The same policy applies to the iOS and Android apps; differences are noted. There is no sign-up or sign-in, and the developer runs no server.

## 1. Information stored only on your device

Trip names and dates, places (name, address, coordinates), tags, notes, and the photos and PDFs you choose are stored only in the app's storage on your device. The developer never receives or sees them.

- **Photos:** The app accesses your photo library only when you pick photos. The photos you pick are copied into the app's storage. (Android: the app does not ask for photo permission; it receives only the photos you pick in the Android photo picker.)
- **PDFs:** Only the PDFs you pick in the Files app (Android: the file picker) are copied into the app's storage.
- **Location:** The app does not request or collect your device's location (GPS). Place coordinates come from places you search for or pick on the map.
- **Deletion:** Deleting a trip, place or document removes it from your device, and deleting the app removes everything. The app does not sync or back up to iCloud or any other service. Like any app, its data may be included in your iPhone's own backups. The Android app excludes its data from Google backup and device transfer.
- **Traveler Info (passport, address, contact):** Traveler Info is encrypted and stored only in this iPhone's keychain. It is not included in iPhone backups or iCloud and is never sent to the developer. Each time you open it, you confirm it's you with Face ID (or Touch ID or your device passcode). The app does not ask for your Korean resident registration number. To delete it: tap [Delete All] in Traveler Info, or turn off your iPhone passcode. If you delete the app and install it again, any remaining Traveler Info is erased the first time the app opens.
  - **Android:** Traveler Info is encrypted with an Android Keystore key, stored only inside the app on this phone, excluded from backups, and never sent to the developer. Each time you open it, you confirm it's you with strong biometrics (such as fingerprint) or your screen lock (PIN, pattern or password). Its contents don't appear in the recent-apps preview, screenshots or screen recordings. To delete it: tap [Delete All], turn off your screen lock, or delete the app (deleting the app erases it right away).
- **Camera:** The camera is used only to read the two lines at the bottom of your passport to fill in Traveler Info. Reading happens on your device, and neither the camera view nor a passport photo is saved. Photos you pick with [Read from photo] are not saved after reading either.

## 2. Information sent to provide features

When you use these features, your device talks directly to the service. The developer does not receive this data.

| Feature | Service | Data sent |
|---------|---------|-----------|
| Place search | iOS: Apple Maps (MapKit) · Android: the device's location search service (Google) | Your search text and the search area |
| Map | Google Maps SDK | Map tile requests (the area you view), device information such as IP address |
| Directions | Apple Maps / Google Maps app (Android: Google Maps or a map app you choose) | Coordinates of the place you ask directions to |
| Import Google Maps list (link) | Google Maps | The ID of the shared list you paste, app language |
| Import Google Maps list (CSV file) | iOS: Apple Maps (MapKit) · Android: the device's location search service (Google) | Place names in the file and the city you enter (to find locations). The file itself is not sent |

These services follow their own privacy policies ([Apple](https://www.apple.com/legal/privacy/) · [Google](https://policies.google.com/privacy)).

## 3. Information collected automatically (analytics, crashes, ads)

We use Google tools to improve the app and keep it free with ads. **The content** of your trips, places, notes, photos and PDFs is never sent.

| Purpose | Tool | Data collected |
|---------|------|----------------|
| Usage analytics | Firebase Analytics | 4 usage events (trip created, place added, visit checked, document added — type only), a random ID created by the app per install, device model, OS version, country/language and other device info, app usage time |
| Crash reporting | Firebase Crashlytics | Crash logs, device model, OS version |
| Advertising | Google AdMob (banners at the bottom of Home and at the end of the schedule list) | Ad impressions and clicks, device information, approximate location derived from IP address |

- **No tracking.** The app does not ask for App Tracking Transparency permission, so it does not use the advertising identifier (IDFA). The Android app does not use the advertising ID either (it does not include the advertising ID permission). Your data is not linked with other companies' apps or websites to track you.
- The developer cannot identify you personally from this data.

## 4. Retention and deletion

- **On-device data:** kept until you delete it or the app.
- **Firebase Analytics:** deleted automatically after 14 months.
- **Firebase Crashlytics:** crash logs are deleted automatically after 90 days.
- **AdMob:** retained under Google's policies.
- **Support emails:** kept for 1 year after we finish replying, then deleted.

## 5. Sharing and international transfers

The developer does not sell or share your personal information. The analytics, crash and ad features in section 3 are processed by Google LLC, and the data may be stored on servers outside your country, including in the United States, for the purposes and periods described above.

## 6. Your rights

You can view, edit or delete your information in the app at any time, and deleting the app removes all on-device data. To access, delete or stop processing of the data in section 3, contact us below.

## 7. Children

The app is not directed to children under 14 and does not knowingly collect their personal information.

## 8. Security

Trip data is stored in the app's sandboxed storage protected by iOS or Android. Communication with outside services is encrypted (HTTPS).

## 9. Contact

- Privacy officer: kimveloper
- Email: kim.veloper@gmail.com

Tapping **Contact Us** in the Home ••• menu opens your Mail app. We use your email address, your message, and the app version, OS version (iOS or Android) and device model filled in below the message (you can delete them before sending) only to reply, and delete them after the period in section 4.

## 10. Changes

If this policy changes, we will post the updated policy and its effective date on this page.
