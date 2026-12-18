# 붕붕스시 · Bung Bung Sushi

2023-2 상명대학교 게임전공 공모전 대상작 「붕붕스시」(대전 액션, Unreal Engine)를 웹에서 바로 플레이할 수 있게 옮긴 판입니다.

- 플레이: https://smug201911188cys.github.io/bungbung-sushi/
- 원작 프로젝트: https://github.com/TRASHES0/BungBung
- 원작 시연 영상: https://youtu.be/oU8Vz1q6WgA
- 인터넷 대전은 PeerJS Cloud로 브라우저끼리 연결합니다. 방 번호는 아는 사람끼리만 나누세요(연결 과정에서 IP 주소가 상대와 중계 서버에 보일 수 있습니다).

## 제작 정보

```
붕붕스시 HTML판

원작 프로젝트
https://github.com/TRASHES0/BungBung
참조 버전 272bbfcdc6121ffb50fbace5ff7acce2d9826ed7
원작 시연 영상 https://youtu.be/oU8Vz1q6WgA
시연 영상 표기 팀원 최용성, 이준엽, 박성준, 김용혁, 윤재형

Unreal Engine 5.2에서 원본 메시와 텍스처, 오디오를 내보내 웹용으로 변환했습니다.
연어초밥, 날치알군함, 참치초밥은 Content/Char_Asset의 원본 모델을 사용했습니다.
도마는 Blender 5.2에서 상판, 테두리 홈, 하단 받침, 물고기 낙인을 새로 모델링했습니다. 나뭇결은 절차적으로 생성한 편백나무 질감입니다.
원작 인트로의 초밥집을 참고해 내장 이미지 생성 도구 ImageGen으로 정면과 경기장 시점의 배경 두 장을 새로 만들었습니다.
카메라, 충돌 물리, AI, 오프닝, UI와 네트워크 대전은 브라우저용으로 새로 구현했습니다.

원본 Content/Sounds에서 사용한 사운드
376556  zagi2  glad-punk-test
703912  migfus20  background-music-loop
395443  plasterbrain  cartoon-fall
321808  lloydevans09  pvc_pipe_hit_3
350905  cabled_mess  jump_c_05
257235  javierzumer  ui-interface-negative
257227  javierzumer  ui-interface-positive
80921   justinbw  buttonchime02up
270554  littlerobotsoundfactory  warpdrive_02
tick

위 목록은 프로젝트에 기록된 원본 파일명을 기준으로 작성했습니다.
외부 배포 전 각 원본 리소스의 사용 조건을 확인하세요.

웹판 사용 도구
Three.js, PeerJS  |  MIT
PeerJS와 함께 배포되는 라이브러리의 라이선스도 HTML에 포함했습니다.
Black Han Sans  |  SIL Open Font License 1.1
라이선스 전문은 HTML의 licenses 항목에 포함되어 있습니다.
```
