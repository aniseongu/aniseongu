성균관대학교 소프트웨어학과에 재학 중이며, 학교생활과 일상에서 발견한 문제를 웹 서비스와 앱으로 해결합니다. 직접 만든 서비스를 배포하고 사용자 피드백을 반영하며, AI를 활용한 개발에서도 설계와 검증을 중요하게 생각합니다.

### Profile

- **이름**: 안성우 (Seongu An)
- **이메일**: [asw3521@g.skku.edu](mailto:asw3521@g.skku.edu)
- **LinkedIn**: <a href="https://www.linkedin.com/in/aniseongu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn 프로필" height="18" align="absmiddle" /></a>

### Selected Projects

#### <img src="https://raw.githubusercontent.com/aniseongu/skku-notice-platform/main/web/public/icon-192.png" width="24" height="24" alt="" align="absmiddle"> 성공

성균관대 공지·인턴·현장실습·모집 정보를 모아 개인별 알림을 제공하는 개인 개발 서비스입니다. 공지 수집·OCR·AI 판정·푸시 파이프라인을 운영하고, 직접 수집에 실패할 때만 AWS Lambda를 사용하는 예비 경로와 호출 상한을 설계했습니다. Supabase RLS로 사용자별 데이터를 분리하고, 계정 전환 시 이전 계정의 데이터가 노출되지 않는지 E2E 테스트로 검증하도록 구성했습니다.

[GitHub](https://github.com/aniseongu/skku-notice-platform) · [서비스](https://skku-notice-platform.pages.dev/)

#### <img src="https://raw.githubusercontent.com/aniseongu/icampus-plus/master/icons/icon128.png" width="24" height="24" alt="" align="absmiddle"> 아캠 플러스

아이캠퍼스 강의·과제 관리를 돕는 Manifest V3 브라우저 확장입니다. 마감 알림, 캘린더 연동, 다크 모드, 강의 재생 목록을 구현하고 Chrome 웹 스토어에 배포해 사용자 피드백을 반영하고 있습니다. Windows의 Chrome·Whale에서 동작을 확인하고 Linux·macOS 자동 테스트를 추가해 브라우저 환경별 호환성을 점검합니다.

[GitHub](https://github.com/aniseongu/icampus-plus) · [Chrome 웹 스토어](https://chromewebstore.google.com/detail/dfbmennlapdcfamcdocebolgclgibmmn)

#### RoboViewX

Unitree Go2 기반 음향·영상 침입 탐지 시스템을 기업 산학협력 5인 팀에서 개발했습니다. 학습용 음원 수집·검수 웹을 구현하고 백엔드·관제 웹 설계에 참여했습니다. 팀 현장 평가에서 침입 21건을 모두 탐지했으며 **2026 AI·SW중심대학 우수작품 경진대회 최우수상**을 수상했습니다.

[수상 결과](https://www.swuniv.kr/72/?bmode=view&idx=175954332) · 소스 비공개

#### grad-eval-agent

졸업 인턴십 요건 판정에서 AI 에이전트가 고정 워크플로보다 효과적인지 비교하는 개인 실험입니다. 비교 조건과 평가 기준을 직접 설계하고 Claude Code의 도움을 받아 구현했습니다. 로컬 Qwen3-4B 모델, 동일한 규칙 엔진과 합성 공고 30건을 활용해 도구 호출·근거 검증·RAG의 효과와 실패 유형을 평가하고 있습니다. 두 방식의 우열은 아직 결론 내리지 않았습니다.

[GitHub](https://github.com/aniseongu/grad-eval-agent) · 평가 진행 중

#### <img src="https://raw.githubusercontent.com/Suuuuug/EatsMine/main/apps/web/public/android-chrome-192x192.png" width="24" height="24" alt="" align="absmiddle"> EatsMine

지역·제철 음식으로 맛집을 탐색하고 방문 기록을 도감과 영토로 모으는 3인 팀 서비스입니다. 마이페이지·공유·지도 검색을 구현하고, PR 협업으로 [비공개 후기 노출 문제](https://github.com/Suuuuug/EatsMine/pull/16)와 [장소 검색 오류](https://github.com/Suuuuug/EatsMine/pull/28)를 개선했습니다.

[GitHub](https://github.com/Suuuuug/EatsMine) · [서비스](https://eatsmine.vercel.app/)

### Other Projects

- **[notion-study-agent](https://github.com/aniseongu/notion-study-agent)** — 강의자료·필기·녹음을 Notion 학습 노트로 정리하는 에이전트 작업 환경. Claude Code와 Codex의 읽기 전용 교차검토(PASS/BLOCK), 중복 방지용 매칭 키와 게시 후 재조회 검증 절차를 설계했습니다. 반복 학습 작업을 재사용 가능한 스킬로 정리했습니다.
- **[CarCheck Lab](https://github.com/aniseongu/carcheck-lab)** — 중고차 리콜·결함 신고·안전 정보를 구매 위험 보고서로 통합하는 Android 앱. 공공 API 결측값의 대체 기준을 명시하고 차종 분류 오류를 수정했습니다. [웹 데모](https://appetize.io/app/7kwjtqs37zesmlnr4zrph553la) · [APK](https://github.com/aniseongu/carcheck-lab/releases/latest/download/CarCheckLab.apk)
- **[직원관리 웹](https://github.com/aniseongu/employee-management-assignment)** — 직원·조직 및 재직 상태 이력 관리 프로젝트. 상태 전이를 검증하고 행 잠금과 트랜잭션으로 변경 이력의 일관성을 유지하도록 구현했습니다.
- **[Xycar ROS Line Tracer](https://github.com/aniseongu/Xycar-ROS-Line-Tracer)** — 실차 라인트레이싱 경험을 바탕으로 재구성한 프로젝트. 카메라 차선 중심 추정, PID 조향, 초음파 센서 기반 장애물 정지를 구현했습니다.

<details>
<summary>그 밖의 저장소</summary>

- [whale-font-override-extension](https://github.com/aniseongu/whale-font-override-extension): 본문은 Pretendard, 코드는 D2Coding으로 바꾸는 웨일 확장
- [youtube-segment-builder](https://github.com/aniseongu/youtube-segment-builder): 사람이 확인한 YouTube 구간의 학습용 오디오 수집 보조 도구
- [Baekjoon-Solutions](https://github.com/aniseongu/Baekjoon-Solutions): 백준 풀이 기록

</details>

### Education

- 성균관대학교 소프트웨어융합대학 소프트웨어학과 (2023.03 입학, 재학 중)

### Experience

- (2026.04 - 2026.12) 스페이스뱅크(주) 산학협력 프로젝트, AI·SW중심대학 우수작품 경진대회 최우수상
- (2026.04 - 현재) GitByte 알고리즘 스터디: 매주 C++ 풀이 발표와 비교 · [스터디 기록](https://docs.google.com/document/d/1dGMls-M6DGa5-z1quWHFi9asdIWO8GksuTnR-v3uydg/edit)
- (2024.04 - 2026.01) 대한민국 공군 병장 전역
- (2023.03 - 2024.01) SCAR 자율주행 동아리 부원

### Awards

- (2026.11.25) 2026 AI·SW중심대학 우수작품 경진대회 최우수상(정보통신기획평가원장상), 성균관대 캐치캐치 팀 · [수상 결과](https://www.swuniv.kr/72/?bmode=view&idx=175954332) · [전자신문](https://www.etnews.com/20261125000418)
- (2026.06.11) 성균色 인성 에세이 대회 최우수상, 성균관대학교 성균인성교육센터

### Certifications

- 정보처리기능사 (2023.12)

### Training

- **Claude Code 101** — Anthropic 공식 교육 수료 (2026.12)
