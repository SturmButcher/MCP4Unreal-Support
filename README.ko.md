# MCP4Unreal 지원

MCP4Unreal의 공식 공개 지원 저장소입니다.

**언어:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

지원 범위: Windows x64의 Unreal Engine 5.8용 MCP4Unreal 1.0.1, 에디터 전용입니다. 다른 엔진 버전, 다른 플랫폼, 패키징된 게임은 지원하지 않습니다.

## 문서

이 저장소는 가이드를 호스팅하지 않습니다. 문서는 플러그인 안의 `Docs` 폴더에 포함되어 있습니다: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: 요구 사항, 플러그인 설치 및 활성화, 에디터 엔드포인트, STDIO 브리지, 설정 확인, 업그레이드 및 제거.
- `QUICK_START.md`: 첫 호출: 상태 확인, 도구와 액터 목록 조회, 변경 사항 미리 보기, 데모 워크플로 실행.
- `CLIENT_SETUP.md`: Streamable HTTP 또는 STDIO로 MCP 클라이언트 연결, 인증 토큰, 클라이언트 템플릿, 확인 방법, 흔한 연결 실패.
- `COMPATIBILITY.md`: 지원되는 엔진과 플랫폼, 다루는 전송 방식과 클라이언트, 선택 모듈에 관한 참고 사항.
- `LIMITATIONS.md`: 1.0.1 릴리스가 다루지 않는 범위와 각 도구 영역의 범위.
- `SECURITY.md`: 플러그인의 보안 가이드: 인증 토큰, 루프백 전용 기본값, 속도 제한, Python 실행, 확인 단계, 지원 보고서의 개인정보 보호.
- `TROUBLESHOOTING.md`: 흔한 증상별 원인과 해결 방법, 지원 번들을 내보내는 방법.
- `EXAMPLES.md`: 플러그인과 함께 제공되는 도구를 사용하는 실습 예제.

## 이슈를 열기 전에

1. MCP4Unreal 및 Unreal Engine 버전을 확인하세요.
2. 기존 이슈를 검색하고 가능한 한 적은 단계로 문제를 재현하세요.
3. [버그 보고](../../issues/new?template=bug_report.yml&language=%ED%95%9C%EA%B5%AD%EC%96%B4) 또는 [기능 요청](../../issues/new?template=feature_request.yml&language=%ED%95%9C%EA%B5%AD%EC%96%B4) 양식을 사용하세요.
4. 한국어로 작성할 수 있으며 영어 번역은 필요하지 않습니다.

Unreal Editor에서 **Open GitHub Issue** 작업(Editor Preferences의 MCP4Unreal 항목, MCP Health 빠른 작업, 크래시 후 표시되는 대화 상자)은 확인 후 브라우저에서 버그 보고 양식을 엽니다. 언어, MCP4Unreal 버전, Unreal Engine 버전, Windows 버전, 요약이 미리 채워집니다. 이 필드를 확인하고 나머지를 추가하세요. 자동으로 제출되는 것은 없습니다.

## 포함할 정보

- MCP4Unreal 버전과 Unreal Engine 버전/빌드.
- Windows 버전, 사용하는 MCP 클라이언트, 연결 방식(Streamable HTTP 또는 STDIO).
- 알고 있다면 정확한 도구 이름.
- 명확한 재현 단계, 예상 결과, 실제 결과.
- 실패한 호출이 `possibly_applied`를 보고했는지 여부.
- 도구 응답의 오류 코드와 메시지, 그리고 보낸 요청 매개변수(먼저 토큰, 비공개 경로, 비공개 이름을 제거하세요).
- 응답에 `truncated` 또는 거부가 포함되었는지 여부.
- 필요한 경우에만 민감한 정보를 제거한 짧은 로그.
- 선택 사항: 정리된 로컬 지원 번들. MCP 클라이언트에서 `diagnostics.preview_support_bundle`을 실행해 결과를 검토한 다음 `diagnostics.export_support_bundle {"confirm_mutation": true}`를 실행하세요. zip은 프로젝트의 `Saved/MCP4Unreal/SupportBundles`에 저장됩니다. 검토한 번들을 첨부한다면 그 `bundle_id`를 적어 주세요.

## 데이터 보호

인증 토큰, 비공개 프롬프트, 미공개 프로젝트 정보, 자격 증명, 비공개 엔드포인트, 절대 경로, 미니덤프 또는 검토하지 않은 지원 번들을 게시하지 마세요. MCP4Unreal은 GitHub 이슈를 자동 생성하거나 번들을 자동 업로드해서는 안 됩니다. 제출 전에 미리 채워진 내용과 첨부 파일을 검토하세요.

보안 취약점은 공개 이슈 대신 [SECURITY.md](SECURITY.md)를 따르세요.
