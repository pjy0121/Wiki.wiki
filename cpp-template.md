# Photo Gallery UI + BGM Stability Implementation Report

## 목표

사진첩을 더 깔끔한 인스타그램식 UI로 정리하고, 첫 실행/맵 이동 시 BGM이 안 나오거나 겹쳐 재생되는 문제를 해결했다. BGM 토글은 텍스트/이모지 대신 깔끔한 아이콘 버튼으로 바꿨다. 새 런타임 의존성은 추가하지 않았다.

## 변경 파일

- `DESIGN.md` 추가
- `src/audio/bgm.ts`
- `src/components/BgmToggle.tsx`
- `src/components/BgmToggle.module.css`
- `src/components/PhotoGallery.tsx`
- `src/components/PhotoGallery.module.css`
- `tests/audio/bgm.test.ts`
- `tests/components/BgmToggle.test.tsx`
- `tests/components/PhotoGallery.test.tsx`
- `tests/components/GalleryAndBgmStyle.test.ts` 추가

## 핵심 구현

### 1. 디자인 기준 문서

`DESIGN.md`를 추가해 이번 UI 방향을 기록했다.

- 게임 UI는 기존 MapleStory 톤 유지
- 사진첩은 게임 프레임감을 줄이고 현대적인 앨범 UI로 분리
- 사진은 pixelated 렌더링이 아니라 자연스럽게 보이도록 처리
- BGM은 사용자 제스처 이후 안정적으로 재생되고, 항상 한 트랙만 들리게 함

### 2. BGM 안정화

`src/audio/bgm.ts`에서 오디오 매니저를 수정했다.

- `pending` 타입을 `TrackId | null | undefined`로 바꿔서 "대기 없음"과 "BGM 끄기 요청(null)"을 구분
- `unlock()`에서 `Howler.ctx.resume()` 가능한 경우 호출
- `play(track)`에서 새 트랙 재생 전 `stopAllExcept(track)` 실행
- 이전 Howl은 `stop()` 후 `volume(0)`으로 확실히 정리
- 새 트랙은 `volume(0)`, `play()`, `fade(0, BGM_VOLUME, FADE_MS)` 순서로 시작
- `getHowl(track)`, `stopAllExcept(next)`, `resumeAudioContext()` private helper 추가
- `audio:bgm`, `audio:mute` 이벤트 payload shape는 유지

의도: `wedding -> null -> ending`처럼 빠른 전환이 와도 이전 BGM이 남아 섞이지 않게 한다. unlock 전 마지막 요청이 `null`이면 아무 곡도 만들거나 재생하지 않는다.

### 3. BGM 토글

`BgmToggle.tsx`:

- `useEffect`로 `eventBus.on('audio:mute')` 구독 추가
- 외부 mute 이벤트가 발생해도 버튼 UI 상태가 동기화되게 함
- 이모지 `🔊/🔇` 제거
- CSS 아이콘용 span 구조 사용: `speaker`, `waveSmall`, `waveLarge`, `slash`
- 버튼에 `data-muted="true|false"` 추가
- 화면 텍스트는 없음. `aria-label`, `title`, `aria-pressed`는 유지

`BgmToggle.module.css`:

- 버튼을 흰색 원형 아이콘 버튼으로 변경
- 모바일 터치 타깃을 `44px x 44px`로 설정
- CSS만으로 스피커/음파/빨간 slash 아이콘을 그림
- muted 상태에서는 wave opacity 0, slash opacity 1

### 4. 사진첩 UI

`PhotoGallery.tsx`:

- `theme` import와 inline Maple-style button styling 제거
- grid 상단에 작은 카메라 느낌의 `galleryMark` 추가
- 썸네일을 `background-image` 버튼에서 실제 `<img>` 렌더링으로 변경
- 상세뷰 구조를 `photoTopBar`, `imageWrap`, `actionBar`로 분리
- 기존 동작 유지: 썸네일 클릭 진입, history 기반 닫기/뒤로가기, 스와이프 이동, 더블탭 좋아요, 좋아요 API hook 흐름

`PhotoGallery.module.css`:

- backdrop blur/opacity를 더 절제
- frame radius를 8px로 정리
- grid는 3 columns, `gap: 1px`, white/minimal Instagram-like surface
- thumbnail/detail image에 `image-rendering: auto`
- thumbnail은 `object-fit: cover`, detail은 `object-fit: contain`
- detail view는 black surface `#050505`
- top bar와 bottom action bar 분리
- icon-only close/like controls
- empty state는 간결한 회색 텍스트 유지

## 테스트 변경

### `tests/audio/bgm.test.ts`

Howl 인스턴스별 mock 배열을 사용하도록 재작성했다.

- unlock 전 Howl 생성/재생 안 함
- unlock 시 마지막 pending track만 flush
- pending `null`은 "재생할 트랙 없음"으로 처리
- suspended audio context에서 `resume()` 호출
- 다른 트랙 전환 시 이전 트랙 `stop()` + `volume(0)`
- `wedding -> null -> ending` 빠른 전환 검증
- 같은 트랙 재요청은 no-op
- mute/unmute localStorage 및 Howler volume 유지
- eventBus `audio:bgm`, `audio:mute` 반응 유지

### `tests/components/BgmToggle.test.tsx`

- 버튼 텍스트가 비어 있는 icon-only 상태 검증
- 접근성 이름 `배경음악 끄기/켜기` 유지
- `data-muted` 상태 검증
- 클릭 toggle 검증
- 외부 `audio:mute` 이벤트 수신 시 UI 동기화 검증

### `tests/components/PhotoGallery.test.tsx`

- 썸네일이 실제 `<img src="...">`를 렌더링하는지 검증
- 상세뷰 진입 후 caption과 position indicator가 유지되는지 검증
- 기존 좋아요/더블탭/스와이프/뒤로가기 테스트 유지

### `tests/components/GalleryAndBgmStyle.test.ts`

정적 CSS 테스트 추가:

- `.thumbImage`, `.largeImage`가 `image-rendering: auto`인지
- `.grid`가 `repeat(3, 1fr)`, `gap: 1px`, `#dbdbdb` 배경인지
- `.photoView`, `.actionBar`가 dark detail surface인지
- BGM toggle이 `44px`, `44px`, `border-radius: 50%`인지

## 검증 명령

```powershell
.\node_modules\.bin\vitest.cmd --run tests/audio/bgm.test.ts tests/components/BgmToggle.test.tsx tests/components/PhotoGallery.test.tsx tests/components/GalleryAndBgmStyle.test.ts
.\node_modules\.bin\vitest.cmd --run
.\node_modules\.bin\tsc.cmd --noEmit
.\node_modules\.bin\vite.cmd build
```

최종 결과:

- focused tests: 4 files / 30 tests passed
- full tests: 58 files / 405 tests passed
- typecheck passed
- build passed
- Vite large chunk warning은 남았지만 이번 변경의 오류는 아님