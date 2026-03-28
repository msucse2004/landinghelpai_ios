# Landing Help AI iOS

현재 iOS는 **Phase 2 thin-client 계획 문서** 상태입니다.

## Architecture

- 전략: WKWebView 기반 thin client
- UI/도메인 로직: `LandingHelpAI_frontend` 재사용
- API: `LandingHelpAI_backend` 공용 사용
- 결제: 웹 결제(mock/Stripe), Apple IAP 미사용

## How To Run (Current)

- 아직 실제 iOS 앱 코드는 미구현
- 데모/핸드오프는 웹 프론트 중심으로 진행
- iOS 개발 단계에서는 Xcode + SwiftUI 기준 예정

## Demo Data / Accounts

백엔드 공용 계정 사용:
- `demo.customer@landinghelp.ai` / `demo1234!`
- admin: `admin` 또는 `demo.admin@landinghelp.ai` / `1234`
- `demo.supervisor@landinghelp.ai` / `demo1234!`

## Mock Payment Notes

- iOS thin client에서도 동일한 웹 결제 flow 사용
- 결제 성공/실패/취소는 백엔드 mock payment 결과를 반영

## Known Limitations

- APNs 푸시/딥링크 미구현
- 키체인 기반 보안 저장 미구현
- 네이티브 파일 선택/카메라 브리지 미구현

## Future Roadmap

1. WKWebView host + 인증 세션 브리지
2. APNs 등록 및 알림 딥링크 핸들러
3. Universal Links 라우팅
4. iOS 권한 브리지(카메라/파일)
5. TestFlight 배포 파이프라인 준비
