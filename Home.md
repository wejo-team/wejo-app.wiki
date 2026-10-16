> 자동 게시 문서 · [원본](https://github.com/wejo-team/wejo-app/blob/de8db607e1b260da2c6de27e9e2325a45ea2fc82/docs/README.md) · [수정 제안](https://github.com/wejo-team/wejo-app/edit/main/docs/README.md)
> Wiki에서 직접 수정하지 말고 원본 문서의 PR로 변경해 주세요.

# WEJO 문서

사람과 에이전트가 함께 사용하는 문서 인덱스입니다. 모든 문서를 한 번에 읽지 않고, **현재 작업에 필요한 문서만 선택해서 읽습니다.** 원본은 이 저장소의 `docs/`입니다. [문서 사이트](https://wejo-team.github.io/wejo-app/)와 [GitHub Wiki](https://github.com/wejo-team/wejo-app/wiki)는 `main` 병합 후 배포되는 열람용 게시본입니다.

## 작업별 시작점

| 하려는 일 | 먼저 읽을 문서 | 추가로 읽을 때 |
| --- | --- | --- |
| 에이전트 작업 시작 | [에이전트 안내](https://github.com/wejo-team/wejo-app/wiki/agent-guide) | 아래 표에서 작업에 맞는 문서만 선택 |
| 로컬 앱 실행·검사 | [로컬 실행](https://github.com/wejo-team/wejo-app/wiki/development-local-development) | 변경할 때 해당 영역의 가이드 |
| 기능 명세 작성·검토 | [기능 명세 인덱스](https://github.com/wejo-team/wejo-app/wiki/specs-README), [팀 작업 흐름](https://github.com/wejo-team/wejo-app/wiki/development-workflow) | 새 명세 작성 시 명세 템플릿 |
| 구현 계획·코드 변경 | [개발 인덱스](https://github.com/wejo-team/wejo-app/wiki/development-README) | 해당 기능 명세와 변경 영역의 가이드 |
| 문서 작성·사이트·Wiki 게시 | [문서 관리](https://github.com/wejo-team/wejo-app/wiki/development-documentation) | 내용이 바뀌는 영역의 문서 |
| PR 작성·검토 | [팀 작업 흐름](https://github.com/wejo-team/wejo-app/wiki/development-workflow) | 코드 검증은 테스트·CI 가이드 |

## 문서의 역할

- [기능 명세](https://github.com/wejo-team/wejo-app/wiki/specs-README): 팀이 합의할 서비스 동작·정책·예외·완료 조건입니다. 구현 여부는 각 명세의 구현 상태와 연결된 PR로 구분합니다.
- [개발 가이드](https://github.com/wejo-team/wejo-app/wiki/development-README): 기술 선택, 코드 책임, 개발·검증 방법입니다.
- [템플릿](https://github.com/wejo-team/wejo-app/wiki/templates-README): 새 문서를 작성할 때 복사하는 양식입니다. 실제 서비스 명세가 아닙니다.
- [에이전트 안내](https://github.com/wejo-team/wejo-app/wiki/agent-guide): 작업 범위 확인, 문서 선택, 검증·보고 원칙입니다.

## 읽기 원칙

1. 이 인덱스에서 현재 작업을 고릅니다.
2. 선택한 문서의 설명과 필요한 절만 읽습니다. 기술 영역별 안내는 개발 인덱스에서 고릅니다.
3. 연결된 문서를 모두 재귀적으로 읽지 않습니다. 작업 범위가 넓어지거나 모르는 계약이 나올 때만 추가로 읽습니다.
4. 문서가 실제 파일·설정과 다르면 차이를 확인하고 해당 변경에서 함께 정리합니다.

검토 중인 변경은 PR에서 확인합니다. 사이트나 Wiki에 게시된 명세라도 해당 기능의 구현·배포까지 끝났다는 뜻은 아닙니다.
