# kook-apps-release · 앱 배포 허브

안드로이드 앱을 폰에서 바로 내려받을 수 있는 **공개 배포 저장소**입니다.
여기에는 **배포용 APK와 버전 정보(JSON), 안내 문서만** 올라갑니다. (소스코드·토큰·개인정보·덤프 파일 없음)

## VoiceTap 바로 다운로드

| 항목 | 링크 |
|---|---|
| 최신 버전 APK (v1.9.3) | [voicetap/VoiceTap-latest-debug.apk](voicetap/VoiceTap-latest-debug.apk) |
| 버전 고정 APK (v1.9.3) | [voicetap/VoiceTap-v1.9.3-debug.apk](voicetap/VoiceTap-v1.9.3-debug.apk) |
| 버전 정보(인앱 업데이트용) | [voicetap/version.json](voicetap/version.json) |

- 최신 APK 직접 링크: `https://github.com/kook6319-oss/kook-apps-release/raw/main/voicetap/VoiceTap-latest-debug.apk`
- 인앱 업데이트 매니페스트: `https://raw.githubusercontent.com/kook6319-oss/kook-apps-release/main/voicetap/version.json`

> **설치 방법**: 폰에서 위 APK를 내려받아 열고, 안내가 나오면 `설정 → 애플리케이션 → VoiceTap → 알 수 없는 앱 설치 허용`을 켜 주세요.
> VoiceTap v1.4.1부터는 앱 안의 `⬆️ 새 버전 … 지금 업데이트` 버튼만 누르면 이 저장소에서 새 APK를 내려받아 설치합니다. **GitHub 토큰은 필요 없습니다.**

## 앱 목록

| 앱 | 폴더 | 상태 | 최신 버전 |
|---|---|---|---|
| VoiceTap | `voicetap/` | 배포 중 | v1.9.3 (versionCode 32) |
| 타임랩스 | `timelapse/` | 준비 중 (자리만 확보) | - |
| 가계부 | `ledger/` | 준비 중 (자리만 확보) | - |

등록된 앱 목록과 각 `version.json` 경로는 [apps.json](apps.json)에 정리되어 있습니다.

## 폴더 구조

```
README.md                 이 안내 문서
apps.json                 등록 앱 목록 · version.json 경로 규약
voicetap/
  version.json            VoiceTap 인앱 업데이트 매니페스트
  VoiceTap-latest-debug.apk   항상 최신 APK (고정 URL)
  VoiceTap-v1.9.3-debug.apk   버전별 APK 보관 (이전: v1.9.2, v1.9.1, v1.9.0, v1.8.3, v1.8.2, v1.8.1, v1.8.0, v1.7.9, v1.7.8, v1.7.7, v1.7.6, v1.7.5, v1.7.4, v1.7.3, v1.7.2, v1.7.1, v1.7.0, v1.6.4, v1.6.3, v1.6.2, v1.6.1, v1.6.0, v1.5.2, v1.5.1, v1.5, v1.4.1)
timelapse/.gitkeep        타임랩스 앱 자리 (예정)
ledger/.gitkeep           가계부 앱 자리 (예정)
```

## 버전 정보 규약 (`<앱>/version.json`)

각 앱 폴더의 `version.json`은 앱이 시작할 때 토큰 없이 읽는 매니페스트입니다.

```json
{
  "versionCode": 31,
  "versionName": "1.9.2",
  "apkUrl": "https://raw.githubusercontent.com/kook6319-oss/kook-apps-release/main/voicetap/VoiceTap-latest-debug.apk",
  "notes": "손 수락 콜 금액·건수 자동 복원, 완료 건수 누락 방지, 쿠팡 상단 추가 콜 배너 자동 펼침·거절, 음성 절전 재가동 수정, 손 거절 카운팅·단건/묶음 표기"
}
```

- `versionCode`: 정수. 설치된 앱의 versionCode보다 크면 업데이트 가능으로 판단합니다.
- `versionName`: 화면에 표시할 버전 이름.
- `apkUrl`: 내려받을 APK 주소(`raw.githubusercontent.com` 고정 URL). 앱은 이 주소를 우선 사용하고, 비어 있으면 `<앱 폴더>/<앱>-latest-debug.apk`의 raw URL로 내려받습니다.
- `notes`: 업데이트 카드에 보여 줄 한 줄 설명.

### 새 버전 올리기

1. 새 APK를 `앱폴더/앱이름-v{버전}-debug.apk`와 `앱폴더/앱이름-latest-debug.apk` 두 곳에 갱신합니다.
2. 같은 폴더의 `version.json`에서 `versionCode`·`versionName`·`notes`를 올립니다.
3. `main` 브랜치에 푸시하면 끝 — 다음 앱 실행(또는 `업데이트 확인`)부터 새 버전 배너가 뜹니다.

## 주의

- 이 저장소는 **공개**입니다. 개인정보·토큰·소스코드·화면 덤프는 올리지 않습니다.
- APK는 개인 기기 직접 설치(사이드로딩)용 디버그 빌드입니다.
