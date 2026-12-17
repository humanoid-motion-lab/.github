# Humanoid Motion Lab

인간 모션과 실측 Unitree G1 행동을 연결해 재현 가능한 학습 후보를 검증합니다.
실측 정상·실패의 관절 관계망을 같은 분석 조건에서 비교하고 원본 관측으로 결과를 확인합니다.
장소·업무·목표 수량은 데이터 적격성과 커버리지 검토 후 결정합니다.

초대를 수락한 팀원은 [온보딩](docs/ONBOARDING.md)에서 담당 저장소를 확인하고,
그 저장소의 README와 시작 프롬프트를 읽습니다.

## 저장소와 책임

| 저장소 | 담당 | 책임 |
| --- | --- | --- |
| [.github](https://github.com/humanoid-motion-lab/.github) | 관리자 | 팀 운영 규칙·온보딩·인수인계 |
| [motion-contracts](https://github.com/humanoid-motion-lab/motion-contracts) | 팀원 3 관리, 전원 검토 | 스키마·행동 ID·G1 관절 매핑 |
| [human-motion-analysis](https://github.com/humanoid-motion-lab/human-motion-analysis) | 팀원 1 | 인간 모션 출처·행동 구간·매니페스트 |
| [g1-success-analysis](https://github.com/humanoid-motion-lab/g1-success-analysis) | 팀원 2 | G1 실측 정상 근거·시계열·정상 그래프 |
| [human-g1-matching](https://github.com/humanoid-motion-lab/human-g1-matching) | 팀원 3 | 인간–G1 매칭·리타게팅·학습 적합성 |
| [g1-failure-analysis](https://github.com/humanoid-motion-lab/g1-failure-analysis) | 팀원 4 | 실패 근거·진단·실패 그래프·후속 검증 후보 |
| [g1-graph-core](https://github.com/humanoid-motion-lab/g1-graph-core) | 팀원 2·4 | 공통 그래프 엔진과 분석 프로필 |
| [g1-graph-comparison](https://github.com/humanoid-motion-lab/g1-graph-comparison) | 팀원 2·4 | 정상·실패 비교 적격성·차이·후보 근거 |
| [motion-integration](https://github.com/humanoid-motion-lab/motion-integration) | 전원 | 결과 통합·학습 후보·시나리오 선정 |

## 작업 흐름

팀원 1의 인간 구간과 팀원 2의 정상 G1 구간을 팀원 3이 받아 매칭합니다.
팀원 2·4는 같은 `g1-graph-core` 버전, 엔진 SHA와 승인 프로필 해시로 그래프를 생성하고
`g1-graph-comparison`에서 공동 검토합니다. 전원이 매칭·비교·진단 결과를 통합합니다.
`motion-contracts`에서 공통 계약을 관리하고 소비 저장소가 승인 버전을 고정합니다.

[작업 규칙](CONTRIBUTING.md) · [데이터 정책](docs/DATA_POLICY.md) ·
[인수인계](docs/HANDOFF.md) · [관리자 시작 프롬프트](docs/START_PROMPT.md) ·
[팀원 공유문](docs/TEAM_MESSAGE.md)

이 저장소는 Private 팀 운영 문서의 기준점입니다. Issue/PR 템플릿은 각 저장소에 둡니다.
[GitHub 설정 기준](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-dot-github-directories-and-repositories)
