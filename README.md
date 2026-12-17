# support-stack

성화 R&D 센터의 배관 서포트 Claude 플러그인이다. 스킬은 `skills/<이름>/SKILL.md`에 둔다.

스킬이 호출하는 사내 HTTP API는 [support-stack-backend](https://github.com/Seonghwa-RnD-Center/support-stack-backend) 저장소에 있다.

## 스킬

| 스킬 | 내용 | API |
|---|---|---|
| `support-dim` | 카탈로그 Type 키, 도면 테이블, 제품 타입으로 치수 값, 계산 칸의 수식과 근거, 도면 PDF를 조회한다. | support-dim-api. 주소는 `SUPPORT_DIM_API_URL`(기본 사내 서버 `http://2PMAI.seonghwa.co.kr:5050`) |
| `support-3d-model` | 클램프 ITEM 이름과 바꿀 치수를 평서문으로 받아 3D 모델(STEP, ISO 그림)을 만들고 현재 폴더에 받는다. 현재는 클램프만 지원한다. | support-3d-modeling-api. 주소는 `SUPPORT_3D_API_URL`(기본 사내 서버 `http://2PMAI.seonghwa.co.kr:5060`) |
