학교생활과 일상에서 겪는 불편을 직접 쓰는 도구로 해결하고 있습니다. 웹과 앱, 브라우저 확장부터 로봇 데이터 도구까지 만들고 개선합니다.

### Profile

- **이름**: 안성우 (Seongu An)
- **이메일**: [asw3521@g.skku.edu](mailto:asw3521@g.skku.edu)
- **LinkedIn**: <a href="https://www.linkedin.com/in/aniseongu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn 프로필" height="18" align="absmiddle" /></a>

### Education

- 성균관대학교 소프트웨어융합대학 소프트웨어학과 (2023.03 입학, 재학 중)

### Experience

- (2026.04 - 2026.12) 스페이스뱅크(주) 산학협력 프로젝트, AI·SW중심대학 우수작품 경진대회 최우수상
- (2026.04 - 현재) GitByte 알고리즘 스터디: 매주 C++ 풀이 발표와 비교 · [스터디 기록](https://docs.google.com/document/d/1dGMls-M6DGa5-z1quWHFi9asdIWO8GksuTnR-v3uydg/edit)
- (2024.04 - 2026.01) 대한민국 공군 병장 전역
- (2023.03 - 2024.01) SCAR 자율주행 동아리 부원

### Skills

<p>
  <img src="https://skillicons.dev/icons?i=cpp,py,kotlin,ts,react,nestjs,fastapi,postgres,supabase,docker,aws,git" alt="C++, Python, Kotlin, TypeScript, React, NestJS, FastAPI, PostgreSQL, Supabase, Docker, AWS, Git" />
</p>

### Projects

| 프로젝트 | 소개와 한 일 | 기술 |
| --- | --- | --- |
| **RoboViewX** | Unitree Go2 사족보행 로봇을 활용한 음향·영상 침입 탐지 프로젝트입니다. (주)스페이스뱅크 산학협력 5인 팀에서 AI 모델, 백엔드, 관제 웹을 같이 설계하고 구현했습니다. 학습용 음원을 모으고 1·2차 검수해 AI팀에 넘기는 라벨링 웹을 만들었습니다. 현장 음향·영상 연동 평가에서 팀은 침입 21건을 모두 탐지했고, 2026 AI·SW중심대학 우수작품 경진대회에서 최우수상(정보통신기획평가원장상)을 받았습니다. 소스코드 비공개. | FastAPI, PostgreSQL, MinIO, Docker |
| **[grad-eval-agent](https://github.com/aniseongu/grad-eval-agent)** | 졸업 인턴십 요건 판정에서 도구를 고르는 AI 에이전트와 고정된 워크플로를 같은 사례로 비교하는 개인 프로젝트입니다. Qwen3-4B 로컬 모델과 BM25 검색으로 유사 사례를 붙이는 RAG를 평가에 활용합니다. 방향과 비교 조건을 정하고 Claude Code와 구현했으며, 모델 평가와 실패 원인 분석은 진행 중입니다. | Python, llama.cpp, Qwen3-4B, MCP, BM25 |
| **[성공](https://github.com/aniseongu/skku-notice-platform)** | 성균관대 공지, 인턴 공고, 현장실습, 동아리·학회 모집을 한곳에 모아 보는 다중 사용자 [웹 앱](https://skku-notice-platform.pages.dev/)입니다(시험 중). 사용자가 직접 넣은 AI 키로 공지가 나에게 맞는지 판정해 웹 푸시로 알리고, 인턴 공고가 졸업 인턴십 요건에 맞는지도 확인해 줍니다. 모집 글은 관리자가 확인한 뒤 공개하고(승인된 운영진의 공식 공고는 바로 공개), 계정별 데이터는 행 수준 보안(RLS)으로 나눕니다. 수집과 OCR은 Oracle Cloud 무료 서버의 타이머로 돌리며, 서버에서 학교에 직접 연결이 안 될 때만 서울 AWS Lambda 창구를 거칩니다. | React, NestJS, Supabase, Python, Cloudflare Pages, Oracle Cloud, AWS Lambda |
| **[EatsMine](https://github.com/Suuuuug/EatsMine)** | BC카드 Eat.pl AI 수익화 챌린지 공모전에 내려고 3명이 GitHub PR로 함께 만든 [웹 서비스](https://eats-mine.vercel.app)입니다. 지역과 제철 음식을 골라 맛집을 찾고, 다녀온 곳을 영토와 도감으로 모읍니다. 마이페이지·디자인 시스템, 도감·영토, 공개 공유, 지도 장소 검색 화면을 만들었고, 팀원 PR을 리뷰해 나만 보기 리뷰가 공개 순위에 잡히는 문제와 사진 위치 정보 노출 등을 찾았습니다. | Next.js, NestJS, Supabase, Drizzle, Vercel |
| **[CarCheck Lab](https://github.com/aniseongu/carcheck-lab)** | 중고차 구매 전 위험을 점검하는 Android 앱입니다. 리콜·결함 신고·안전 등급과 구매 성향을 한 보고서로 묶었습니다. 공공 API가 빈 값을 주면 0점으로 치지 않고 기준값으로 채운 뒤 화면에 밝힙니다. | Kotlin, AWS Lambda, DynamoDB |
| **[iCampus Plus](https://github.com/aniseongu/icampus-plus)** | 아캠체크를 바탕으로 아이캠퍼스 즐겨찾기 과목의 강의와 과제를 모아 보고, 마감 알림과 다크 모드를 제공하도록 개선한 브라우저 확장입니다. Chrome 웹 스토어에 게시해 580건 넘게 설치됐고, 사용자 제보를 받아 계속 고치고 있습니다. | JavaScript |
| **[Xycar ROS Line Tracer](https://github.com/aniseongu/Xycar-ROS-Line-Tracer)** | SCAR 자율주행 동아리에서 자이카 실차의 카메라로 검은 선을 따라가는 PID 주행을 했습니다. 2026년에 C++14로 다시 작성했습니다. | ROS Noetic, OpenCV, C++ |
| **[직원관리 웹](https://github.com/aniseongu/employee-management-assignment)** | ERD를 바탕으로 직원 등록·수정과 재직 상태 변경 이력을 관리합니다. 허용되지 않는 상태 변경은 서버에서 막습니다. | Express, PostgreSQL |

<details>
<summary>그 밖의 저장소</summary>

- [notion-study-agent](https://github.com/aniseongu/notion-study-agent): 강의 영상·PDF·필기를 Claude Code와 Codex가 서로 검토하며 Notion 노트로 정리하는 규칙과 스킬
- [whale-font-override-extension](https://github.com/aniseongu/whale-font-override-extension): 본문은 Pretendard, 코드는 D2Coding으로 바꾸는 웨일 확장
- [youtube-segment-builder](https://github.com/aniseongu/youtube-segment-builder): 사람이 확인한 YouTube 구간의 학습용 오디오 수집 보조 도구
- [Baekjoon-Solutions](https://github.com/aniseongu/Baekjoon-Solutions): 백준 풀이 기록

</details>

### Awards

- (2026.11.25) 2026 AI·SW중심대학 우수작품 경진대회 최우수상(정보통신기획평가원장상), 성균관대 캐치캐치 팀 · [수상 결과](https://www.swuniv.kr/72/?bmode=view&idx=175954332) · [전자신문](https://www.etnews.com/20261125000418)
- (2026.06.11) 성균色 인성 에세이 대회 최우수상, 성균관대학교 성균인성교육센터

### Certifications

- 정보처리기능사 (2023.12)
