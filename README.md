# Fate Five 지역 지도

복셀(작은 정육면체 블록)로 만든 판타지 지역 지도 71장. Firebase Hosting으로 배포하는 정적 웹사이트입니다(서버 코드 없음).
100% AI USE VIVECODING

## 폴더 구조

```
public/                  ← Firebase가 그대로 올리는 폴더
  index.html             화면 틀 + 스크립트를 불러오는 순서
  css/style.css          전체 스타일
  js/core/               엔진: voxel.js(복셀·셰이더), kit.js·kit2.js(지형·건축 도구)
  js/audio/              manifest.js(소리 파일 목록·크레딧), audio-map.js(지도별 음악·환경음)
  js/fx.js               날씨·셰이더 효과
  js/app.js              카메라·UI·조작·상호작용
  maps/<분류>/_kit.js     분류 공용 도구(왕국·틈새의 땅·오라리오만 있음)
  maps/<분류>/<지도>/     바깥 지도 1개 + 그 안의 하위 지도(실내 등)
  audio/{bgm,amb,sfx}/   배경음악·환경음·효과음(mp3)
```

| 폴더 | 분류 | 지도 폴더 (괄호 = 하위 지도 수) |
|---|---|---|
| `maps/dungeon/` | 던전 | `ashen/` · `forest/` · `cathedral/` · `abyss/` · `frost/` |
| `maps/village/` | 마을 | `millbrook/` (+2) · `harbor/` (+2) · `ironhollow/` (+5) · `silverleaf/` (+2) · `harvest/` (+2) |
| `maps/kingdom/` | 왕국 | `market/` (+1) · `elmrow/` (+2) · `canal/` (+1) · `castlegate/` (+1) · `innerkeep/` (+1) |
| `maps/magic/` | 마법도시 | `academy/` (+2) · `alembic/` (+2) · `stellaris/` (+2) · `cogspire/` (+2) · `lunaris/` (+2) |
| `maps/lands/` | 틈새의 땅 | `leyndell/` (+1) · `flamepeak/` (+1) · `mohgwyn/` (+1) · `elphael/` (+1) · `farum/` (+1) |
| `maps/orario/` | 오라리오 | `babel/` (+1) · `mistress/` (+1) · `hestia/` (+3) · `loki/` (+1) · `freya/` (+1) |

예: `maps/village/ironhollow/` 안에 `ironhollow.js`(바깥) · `ironhollow-forge.js` · `ironhollow-mine.js` 등.

## 지도 추가·삭제

1. `maps/<분류>/<지도id>/<지도id>.js` 파일을 만들거나 지웁니다.
2. `public/index.html` 아래쪽 `<script src=...>` 목록에 한 줄 넣거나 뺍니다. **목록 순서 = 탭 순서**이고, 분류 공용 `_kit.js`보다 뒤, `js/audio/manifest.js`보다 앞이어야 합니다.
3. 소리를 바꾸려면 `js/audio/audio-map.js`, 기본 날씨는 `js/fx.js`의 `DEFAULTS`에 지도 id를 넣습니다.

## 내 컴퓨터에서 보기

```bash
npx serve public
```
(파일을 더블클릭해 열면 소리가 안 나옵니다. 반드시 위처럼 띄워서 보세요.)

## 배포

1. Firebase 콘솔에서 프로젝트를 만들고, `.firebaserc`의 `YOUR_FIREBASE_PROJECT_ID`를 그 프로젝트 ID로 바꿉니다.
2. 처음 한 번: `npm install -g firebase-tools` → `firebase login`
3. 배포: `firebase deploy --only hosting`

## 참고
- 3D 엔진 three.js r128은 cdnjs에서 불러옵니다.
- 소리 파일은 모두 CC0(자유 이용) 또는 직접 합성. 출처는 `js/audio/manifest.js`의 `credits`.
