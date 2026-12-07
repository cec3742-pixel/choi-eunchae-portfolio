# DESIGN.md — 최은채 포트폴리오

awesome-design-md의 9개 섹션 형식을 따라 정리한 이 포트폴리오의 디자인 규칙입니다.
이 파일을 HTML과 같은 폴더에 두면, 나중에 AI나 다른 사람이 수정할 때도 같은 톤을 유지할 수 있습니다.

## 1. Visual theme & atmosphere
- 키워드: 밝음, 긍정, 단정함. "Learning, Growing, Creating" 표지 PDF의 무지갯빛 방울에서 출발.
- 면접용이므로 장식보다 작품이 먼저 보이게. 밀도는 여유 있게, 작품 이미지는 크게.
- 그라데이션과 방울은 첫 화면(표지)과 카드 안에서만 사용.

## 2. Color palette & roles
| 토큰 | 값 | 역할 |
|---|---|---|
| canvas | #FBEAF2 | 기본 배경(연핑크) |
| canvas-alt | #FFF5F9 | 분야 섹션 교차 배경 |
| surface | #FFFFFF | 카드, 칩, 입력 |
| ink | #1C1A1F | 제목, 본문, 주요 버튼 |
| ink-muted | #6B6370 | 보조 문장, 캡션 |
| accent | #D93A78 | 링크, 포커스, 선택, 작은 강조에만 |
| line | rgba(28,26,31,.10) | 구분선, 칩 테두리 |
| iris(pink/mint/sky/lav/peach) | #FFB6D9 #C3F0DB #C2E0FF #DCC6FF #FFD9BD | 방울·카드 그라데이션 전용 |

## 3. Typography
- 서체: Pretendard 하나로 통일 (제목 800, 본문 400).
| 토큰 | 크기 | 굵기 | 행간 | 자간 |
|---|---|---|---|---|
| display-xl | clamp(56,9vw,116px) | 800 | 0.95 | -0.045em |
| display-lg | clamp(40,5vw,64px) | 800 | 1.0 | -0.045em |
| display-md | clamp(30,3.4vw,44px) | 800 | 1.05 | -0.04em |
| headline | 21px | 700 | 1.3 | -0.02em |
| body-lg | 18px | 400 | 1.6 | -0.01em |
| body | 16px | 400 | 1.65 | -0.01em |
| caption | 13px | 600 | 1.3 | 0 |
- 제목 크기를 줄여도 자간 비율은 유지.

## 4. Components
- Primary 버튼: ink 알약, 흰 글자, 높이 48px, 좌우 22px.
- Icon 버튼: 지름 52px 원, ink 배경.
- Glass pill: 흰색 60% + 블러, 1.5px 흰 테두리 (표지와 내비 전용).
- Work card: surface, radius 20, 안쪽 여백 12, 썸네일 radius 14.
- Tag: radius 6, 13px, accent 9% 배경.
- Chip: surface 알약, line 테두리.

## 5. Layout
- 간격: 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 64 · 96px. 섹션 위아래 96px(모바일 64px).
- 최대 폭 1240px, 좌우 여백 max(5vw,16px).
- 작업은 분야별 독립 섹션. 대표작 1개는 전체 폭, 나머지는 2열(3D는 3열).

## 6. Depth & elevation
- e0: 평평, 그림자 없음 (섹션 배경)
- e1: 0 1px 2px rgba(28,26,31,.06) (칩, 태그)
- e2: 0 12px 32px rgba(150,50,100,.10) + 흰 테두리 (카드, 내비)
- e3: 2px accent 링 (포커스, 선택)
- 위계는 투명도가 아니라 표면 높이로 표현.

## 7. Do's & Don'ts
- Do: 모든 버튼은 알약 또는 원. 제목 자간은 항상 좁게. 화면 하나에 그라데이션 카드는 1~2개.
- Do: 작품 이미지가 주인공. 설명은 2줄 안팎.
- Don't: 섹션 배경에 그라데이션 (표지 제외). accent로 버튼 채우기. ink·ink-muted 외의 회색 글자.
- Don't: 귀여운 손글씨체, 튀는 효과(반짝이, 젤리), 이모지 아이콘.

## 8. Responsive
- 900px 이하: 3열 → 2열. 640px 이하: 1열, 대표작도 일반 비율.
- 터치 대상 최소 44px. 분야 메뉴는 가로 스크롤.

## 9. Agent prompt guide
"연핑크 #FBEAF2 배경, 거의 검정 #1C1A1F 글자, Pretendard 하나로 제목 800 좁은 자간, 본문 400.
버튼은 검정 알약, 강조색 #D93A78은 링크·포커스에만. 카드는 흰색 radius 20, 그라데이션은 카드 안에서만."
