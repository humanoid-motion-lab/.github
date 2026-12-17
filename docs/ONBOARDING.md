# 팀 온보딩

1. Organization 초대를 수락하고 2FA 및 담당 저장소 접근을 확인합니다.
2. `git --version`, `gh --version`, `gh auth status`로 기존 환경을 확인합니다. 필요한 경우
   `gh auth login -h github.com --web`을 실행합니다.
3. [역할표](../README.md)의 담당 저장소를 `gh repo clone humanoid-motion-lab/<repo>`로 Clone하고
   해당 README의 환경 명령을 실행합니다. Python 저장소는 WSL2 Ubuntu 또는 Linux x86-64,
   uv와 Python 3.12를 사용합니다.
4. 담당 저장소 루트에서 Codex를 열고 `docs/START_PROMPT.md`를 전달합니다.
   팀원 4의 A01 절차는 [실패 분석 A01 시작 문서](https://github.com/humanoid-motion-lab/g1-failure-analysis/blob/main/reports/NEXT_PHASE_PLAN.md)에도 있습니다.
5. [협업 규칙](../CONTRIBUTING.md)과 [인수인계](HANDOFF.md)에 따라 첫 Issue와 검토자를 정합니다.

| 게이트 | 확인 항목 |
| --- | --- |
| G0 | 담당 저장소 Clone·스모크, 원격 CI 확인, 공통 계약 검토·승인 |
| G1 | 팀원 1·2·4의 데이터 목록·접근·라이선스·실측 여부 |
| G2 | 공통 행동 1종의 end-to-end 확인과 합성 결과 구분 |
| G3 | 승인된 매칭 목록 및 정상·실패 비교·진단 결과 통합 |
| G4 | 필수 행동 커버리지, 데이터 품질과 구현 난이도를 근거로 시나리오 결정 |
