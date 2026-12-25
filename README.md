# 대항해시대 II 세이브 에디터 (Python + Tkinter)

코에이 *대항해시대 II* (Koukai 2 / Uncharted Waters 2) 의 세이브 파일
(`KOUKAI2.DAT`) 및 게임 실행 데이터 (`MAIN.EXE`) 를 직접 바이트 단위로 편집하는
GUI 도구.

원본 Borland Turbo C / DOS 시절의 `HORIEDIT.C` 를 분석해 Python 으로 재구현
하고, horiedit 가 다루지 않던 영역(MAIN.EXE 의 함선 ROM 데이터 등)을 추가했다.

- Repository: https://github.com/genishs/dh2-py-editor
- Releases: https://github.com/genishs/dh2-py-editor/releases

## 바로 시작하기

**① 설치** — 윈도우 키 → `터미널` 을 열고 아래 한 줄을 입력합니다. (처음 한 번만)

```
winget install genishs.Koukai2Editor
```

**② 실행** — 터미널을 **닫았다가 새로 연 뒤**, 게임 폴더로 이동해서 실행합니다.

```
cd "D:\Saved Games\dos\game\koukai2"
koukai2-editor
```

- 첫 줄의 경로는 본인의 게임 폴더(`KOUKAI2.DAT` 가 있는 폴더)로 바꾸세요.
  경로에 띄어쓰기가 있으면 꼭 큰따옴표(`" "`)로 감싸야 합니다.
- 게임 폴더에서 실행하면 저장 파일을 자동으로 열어 바로 편집 화면이 뜹니다.
- 편집 전에 `KOUKAI2.DAT`·`MAIN.EXE` 를 백업하고, 게임은 끈 상태에서 편집하세요.
- 직접 내려받는 방법·자세한 안내는 아래 [빠른 시작](#빠른-시작-배포판-사용)을 보세요.

**③ 다음부터는 아이콘으로** — 저장 파일을 열면 「바탕화면에 바로가기를 만들까요?」
라고 묻습니다. **[예]** 를 누르면 바탕화면에 `대항해시대 II 세이브 에디터` 아이콘이
생기고, 다음부터는 터미널 없이 **아이콘만 더블클릭**하면 그 세이브로 바로 열립니다.
([바탕화면 바로가기](#바탕화면-바로가기와-삭제) 참조)

**삭제할 때** — 바탕화면 아이콘이 남지 않도록 **이 순서로** 지웁니다.

```
koukai2-editor --remove-shortcuts
winget uninstall genishs.Koukai2Editor
```

---

## 빠른 시작 (배포판 사용)

> 💡 **이 프로그램은 게임 폴더에 설치할 필요가 없습니다.**
> 아무 곳에나 두고 실행한 뒤, 게임 폴더 안의 저장 파일(`KOUKAI2.DAT`)만
> 선택하면 됩니다.

### 설치 방법 A — 명령 한 줄로 설치 (권장)

브라우저의 다운로드 경고를 아예 만나지 않는 방법입니다.

1. 키보드에서 **윈도우 키**를 누르고 `터미널` 을 입력해
   **터미널**(또는 PowerShell)을 엽니다.
2. 아래 한 줄을 붙여넣고 Enter:

   ```
   winget install genishs.Koukai2Editor
   ```

3. 설치가 끝나면, 터미널에 `koukai2-editor` 를 입력해 언제든 실행할 수
   있습니다. (업데이트는 `winget upgrade genishs.Koukai2Editor`)
   터미널 없이 쓰고 싶다면 아래 [바탕화면 바로가기](#바탕화면-바로가기와-삭제) 를 만드세요.
   삭제는 `koukai2-editor --remove-shortcuts` → `winget uninstall genishs.Koukai2Editor` 순서입니다.

### 설치 방법 B — 직접 다운로드

1. [Releases](https://github.com/genishs/dh2-py-editor/releases) 에서 최신
   **`koukai2_editor-windows.zip`** 을 받아 **아무 폴더에나** 압축을 푼다.
   (`koukai2_editor.exe` 를 직접 받아도 되지만, 브라우저가 경고를 띄울 수 있다 —
   아래 [다운로드가 막힐 때](#다운로드가-막힐-때) 참조.)
2. `koukai2_editor.exe` 를 더블클릭 → GUI 창이 뜬다.

### 처음 실행했을 때

1. 저장 파일을 고르는 창이 뜨면, **게임이 설치된 폴더**에서 `KOUKAI2.DAT`
   를 찾아 선택한다. (게임에서 한 번이라도 저장해야 편집할 내용이 생긴다.)
2. 편집할 저장 칸(슬롯)을 고른다.
3. 원하는 탭에서 값을 바꾸고 저장한다. 게임을 다시 실행하면 적용되어 있다.

같은 내용이 프로그램 안 **[도움말] ▸ [처음 사용 안내]** 에도 있습니다.

### 바탕화면 바로가기와 삭제

**만들기** — 저장 파일을 고르면(또는 바로가기가 아직 없는 게임 폴더에서 실행하면)
「바탕화면에 바로가기를 만들까요?」 라고 한 번 묻는다.

- 바로가기의 **시작 위치는 세이브가 있는 폴더**라서, 아이콘을 더블클릭하면 게임
  폴더에서 실행한 것과 같아져 세이브가 자동으로 열린다.
- 이름은 `대항해시대 II 세이브 에디터`, 아이콘은 프로그램 아이콘이다.
  바탕화면이 OneDrive 로 옮겨진 PC 에서도 Windows 가 알려주는 실제 바탕화면에 만든다.
- **「다시 묻지 않기」** 를 체크하면 시작할 때 더 묻지 않는다. 나중에 만들려면
  **[도움말] ▸ [바탕화면 바로가기 만들기]** 를 누른다.
- 이미 만들어져 있으면 다시 만들지 않는다. 다른 게임 폴더의 세이브를 고르면
  기존 바로가기의 시작 위치를 고칠지 묻는다. 프로그램(exe)을 다른 폴더로 옮겨서
  바로가기가 끊기면 다음 실행 때 다시 묻는다.
- 바로가기를 만들지 못해도(권한 등) 프로그램은 그대로 쓸 수 있고, 안내만 뜬다.
  소스(`python koukai2_editor.py`)로 실행할 때는 묻지 않는다 — exe 로 실행할 때만 만든다.

**제거** — winget 으로 삭제할 때는 우리 프로그램이 실행될 기회가 없어서, 바탕화면
바로가기는 **삭제 전에** 프로그램 자체 기능으로 지운다. 아래 순서를 지킨다.

```
koukai2-editor --remove-shortcuts
winget uninstall genishs.Koukai2Editor
```

- `--remove-shortcuts` 는 창을 띄우지 않고, 지운 바로가기 목록을 터미널에 출력한 뒤
  종료한다 (성공 시 종료 코드 0, 일부라도 못 지우면 1). 이 프로그램은 창 프로그램이라
  터미널이 결과를 기다려 주지 않으므로, 종료 코드가 필요하면 `start /wait koukai2-editor
  --remove-shortcuts` (cmd) 또는 `koukai2-editor --remove-shortcuts | Out-Host` (PowerShell)
  로 실행한다.
- **이 프로그램을 가리키는 바로가기만** 지운다 (대상이 `koukai2-editor.exe` /
  `koukai2_editor.exe` 인 `.lnk`; 바탕화면과 시작 메뉴를 훑는다). 이름만 같고 다른
  프로그램을 가리키는 바로가기는 건드리지 않는다. 프로그램 안에서는
  **[도움말] ▸ [바로가기 제거]** 로도 같은 일을 할 수 있다 (지울 목록을 먼저 보여준다).
- zip 으로 받아 쓴 경우에도 같다: `--remove-shortcuts` 를 한 뒤 폴더를 지우면 된다.

> **백업 권장** — 편집 전 `KOUKAI2.DAT` 와 `MAIN.EXE` 를 백업하세요.
> `MAIN.EXE.bak` 가 동봉되어 있으면 그것이 원본이므로 보존하세요.
> 게임(DOSBox 등)은 완전히 종료한 뒤 편집하세요.

### 다운로드가 막힐 때

Chrome 이 **"일반적으로 다운로드되지 않는 파일입니다 / 위험할 수 있습니다"** 라고
막거나, 실행할 때 파란 SmartScreen 창이 뜨는 경우가 있다.

**바이러스가 발견된 것이 아니다.** 이 프로그램에는 **코드 서명 인증서가 없다**
(개인 취미 프로젝트라 유료 인증서를 쓰지 않는다). Chrome 과 SmartScreen 은
"서명자 평판 + 파일 평판" 으로 위험도를 판단하는데, 서명이 없으면 평판이 릴리스
마다 0 에서 다시 시작하기 때문에 나오는 경고다.

받는 방법:

| 상황 | 대처 |
|---|---|
| 다운로드 자체가 막힘 | Releases 의 **`.zip`** 을 받는다. 보통 경고 없이 받아진다. |
| `.exe` 를 받다 경고가 뜸 | Chrome 다운로드 목록에서 해당 항목의 **⋮ → 계속** (또는 "무시하고 계속") |
| 실행 시 SmartScreen 파란 창 | **추가 정보 → 실행** |
| 그래도 못 믿겠음 | Release 의 `SHA256SUMS.txt` 와 대조하거나, 아래 [빌드](#빌드) 로 직접 만든다. |

체크섬 확인 (PowerShell):

```powershell
Get-FileHash .\koukai2_editor.exe -Algorithm SHA256
```

#### 코드 서명 상태

현재 배포되는 `.exe` 에는 코드 서명이 없다.
[SignPath Foundation](https://signpath.org/) 의 오픈소스 무료 코드 서명
프로그램에 신청했으나 **프로젝트 인지도(스타·외부 언급 등) 요건 미달로
보류**되었다 (품질 문제가 아니라 가시성 요건이며, 인지도가 쌓이면 재신청
예정). 그때까지는 다운로드 경고를 원천 우회하는
**[설치 방법 A (winget)](#설치-방법-a--명령-한-줄로-설치-권장)** 사용을 권한다.

역할 구분·빌드/서명 절차·개인정보 처리는 [`CODE_SIGNING_POLICY.md`](CODE_SIGNING_POLICY.md)
에 문서화되어 있다.

### ⚠️ 알려진 주의사항

- **리스본 (항구 #0) 의 상업치 편집은 권장하지 않습니다.** 항구 경제 테이블의
  시작 위치 (`slot + 0x5DE3`) 가 항구 구조체 배열 끝의 페어웰 (#129) 좌표 영역과
  4 byte overlap 됩니다. 리스본 commerce 를 극단값으로 바꾸면 페어웰의 지도
  좌표가 같이 바뀌어 게임의 지도 표시/이동에 문제가 생길 수 있습니다.
  ([analysis_I §4](analysis/analysis_I_port_economy.md) 참조)
  - 안전: 항구 1..128 의 상업/공업치는 자유 편집 가능.
  - 권장 우회: 리스본의 경제를 키우고 싶다면 다른 항구 (예: 세빌리아) 를
    먼저 시도해 보세요.
  - 본 caveat 의 실제 영향은 사용자 검증 진행 중 — 영향이 없음이 확인되면
    삭제 예정.

`.exe` 는 다음 순서로 세이브 파일을 찾고, 모두 실패하면 GUI 파일 선택
대화상자를 띄운다.

1. 명령행 인자로 받은 경로
2. 현재 작업 디렉토리(cwd) 의 `KOUKAI2.DAT` (또는 소문자 `koukai2.dat`)
3. 실행파일 자체가 위치한 폴더의 `KOUKAI2.DAT`
4. (개발 환경) 소스 트리의 `originalgame/koukai2/KOUKAI2.DAT`

---

## 기능

### UI 개요

```
┌────────────────────────────────────────────────────┐
│  [세이브 슬롯]  ① ② ③ ④ ⑤   [프로그램 종료]       │
│                 ⑥ ⑦ ⑧ ⑨ ⑩                          │
├────────────────────────────────────────────────────┤
│  [주인공][인물][선박][항구][게임 전체]  ← 탭        │
│                                                    │
│       ... 선택한 탭의 폼 ...                       │
│                                                    │
├────────────────────────────────────────────────────┤
│  저장 파일: KOUKAI2.DAT | 세이브 칸: 1 | 주인공: ...│
└────────────────────────────────────────────────────┘
```

상단 슬롯 라디오를 클릭하면 해당 슬롯이 로드되고 모든 탭 내용이 갱신된다.
빈 슬롯은 비활성 상태로 표시.

창 크기를 바꾸면 화면이 따라 늘고 줄어든다 (최소 800×620). 내용이 창보다 크면 잘리지 않고
스크롤이 생기고, 저장·적용 같은 실행 버튼은 항상 아래쪽에 보인다. 마우스 휠은 숫자 입력칸·
드롭다운의 값을 바꾸지 않는다 (실수 방지 — 값은 화살표나 키보드로 바꾼다).

### 주인공 탭 (구현 완료)

현재 슬롯의 6명 주인공을 콤보박스로 골라 능력치/자금을 편집.

| 항목 | 위젯 | 비고 |
|---|---|---|
| 무역 명성 | Spinbox | 0~65535 |
| 해적 명성 | Spinbox | |
| 모험 명성 | Spinbox | |
| 친밀도 (포/스/오/잉/이/네) | Spinbox | -100 ~ +100 (저장은 0~200) |
| 작위 (peer) | Combobox | 알(c_hero=5) → 이탈리아 작위, 그 외 → 일반 작위 |
| 자금 | Spinbox | 0 ~ 0xFFFFFFFF, 모든 주인공 공유 |

`[다시 불러오기]` `[저장]` 두 버튼. 저장 시 `fp.flush()` 보장.

### 인물 탭

좌우 분할. 좌측에서 처음/마지막 이름 부분 일치로 검색해 결과 Treeview
(번호·이름·항구) 표시. 행 선택 시 우측 폼으로 로드.

| 그룹 | 필드 |
|---|---|
| 이름 | 처음 이름 / 마지막 이름 (각 13 byte EUC-KR) |
| 능력치 | 통솔, 항해, 지식, 직감, 공구, 검술, 매력, 행운 (Spinbox 0~255) |
| 레벨/경험 | 항해 레벨/경험, 전투 레벨/경험 |
| 능력 (비트) | 점술 / 회계 / 구급 / 지도작성 / 검술메뉴 (Checkbutton) |
| 현재 소속 (디코드 라벨) | "조안의 동료" / "(모집 가능)" / "(정착 — 항구이름, 여관·술집(가설))" / "(NPC 카탈로그 #0xNN)" — pos 값 자동 분해 |
| 소속 변경 (Combobox) | 안전한 옵션만 노출: 6 hero 동료 / 모집 가능 / 항구 정착민. 선택 시 pos 자동 설정 |
| 소속 (pos byte) | 0..255 Spinbox — 고급/직접 값. 255 = 정착민 / 254 = 모집 가능 / 0·10·20·30·40·50 = hero / 그 외 0..68 = NPC 카탈로그 (충돌 가능). 인물 #0..#5 변경 비권장 |
| 정착 항구 | 130개 Combobox (`pos == 0xFF` 일 때만 활성, pos 를 255 로 바꾸면 즉시 활성화) |

저장 시 잘못된 입력은 messagebox 로 차단.

### 선박 탭

내부 sub-Notebook 으로 [나의 함대] / [원래 함선 정보] 두 화면.

**나의 함대** (`hero_ship_edit` 대응) — 좌측 함대 목록 + 우측 13항목 폼.
함선 종류 변경 시 Ship5.bform 비트 합성 + 모든 클램프 체인 자동 적용,
cargo 자동 재계산.

**원래 함선 정보** (`org_ship_edit` 대응) — 좌측 25종 목록 + 우측 폼.
한도 변경 시 그 종류를 사용 중인 나의 함대의 모든 배에 클램프 자동 전파.
이름 변경은 `state.ship_name` 캐시도 동기화.

| 항목 | 설명 |
|---|---|
| 배이름 | Ship5.name (18 byte 한글) |
| 추진력 (lsail) | record +3 / Ship4.lsail |
| 선회력 (lrudder) | record +2 / Ship4.lrudder |
| 등장공업치 (kogyo) | record +0 (u8). 표시값 = 저장값 × 10 |
| 최대 내구도 (lhull) | record +1 (u8 직접) |
| 최대 적재량 (capacity) | record +6 (u16 LE) / Ship4.capacity |
| 최대 승무원 (lcrew × 10) | record +4. 저장 시 //10 |
| 필요 승무원 (dcrew) | record +5 / Ship4.dcrew |
| 최대 무기수 (lnowea) | record +8 / Ship4.lnowea |

> 함선당 12 byte record (analysis_G 확정) — 슬롯 내 `+0x528F`,
> `MAIN.EXE @ 0x0407D8`. horiedit.h 의 `ship4_addr = 0x5291` 은 이 record
> 의 +2 (lrudder) 부터 시작 → off-by-2. 첫 두 byte `[kogyo, lhull]` 은
> horiedit 가 다루지 않던 영역.

### 항구 탭

내부 sub-Notebook 두 화면: [상업치 · 공업치] / [공급 수치 (효과 불확실)].

**상업치 · 공업치** — 130 항구의 상업치 / 공업치를 슬롯별로 편집 ([`analysis_I`](analysis/analysis_I_port_economy.md)).

| 항목 | 위치 (slot 기준) | 표시 | 비고 |
|---|---|---|---|
| 상업치 | `+0x5DE3 + idx*37 + 0` (u16 LE) | Spinbox 0..65535 | 게임 자연 범위 0..1000 |
| 공업치 | `+0x5DE3 + idx*37 + 4` (u16 LE) | Spinbox 0..65535 | |

> ⚠️ 리스본 (idx 0) 의 상업치는 페어웰 (idx 129) 의 좌표 영역과 데이터가
> overlap. 위의 "알려진 주의사항" 참조.

**공급 수치 (효과 불확실)** — 물가에 영향을 주는 공급 수치 (record 의 +14..+23) 를 편집한다
([`analysis_J`](analysis/analysis_J_port_supply.md), 시험 기능, 슬롯 저장 파일만 필요).
slot `+0x5DE3 + idx*37 + 14` 부터 10 byte/port — 표준 항구(0..99) ASCII digit/dot 인코딩.
상업치·공업치와 마찬가지로 상단 [저장] 으로 슬롯에 반영된다.

### 게임 전체 (모든 세이브) 탭

세이브 슬롯이 아니라 **게임 폴더의 파일**(`MAIN.EXE`, `WORLDMAP.LZW`)을 고치므로, 그 게임 폴더의
**모든 세이브와 새 게임**에 똑같이 적용된다. 탭 맨 위에 대상 파일·반영 방식·되돌리는 법 안내가 있고,
[도구] 메뉴의 「신조 내구도 상한...」·「운하 개통 / 원상복원...」은 아래 해당 sub-tab 으로 바로 이동한다.

**함선 두 sub-tab 은 분석이 완전치 않은 시험 기능이므로, 게임이 정상 실행되지 않을 수 있다. 편집 전
KOUKAI2.DAT 와 MAIN.EXE 백업 필수.**

내부 sub-Notebook 4개:

| Sub-tab | 위치 | 검증 | 반영 | 편집 항목 |
|---|---|---|---|---|
| **함선 기본 성능 (Ship4 ROM)** | MAIN.EXE @ 0x0407DA | 확정 (시험 기능) | 상단 [저장] | lrudder/lsail/lcrew×10/dcrew/capacity/lnowea |
| **함선 이름·모양 (Ship5 ROM)** | MAIN.EXE @ 0x040566 | 확정 (시험 기능) | 상단 [저장] | name(18B)/sform/bform 상위 4비트 |
| **신조 내구도 상한** ([analysis_N](analysis/analysis_N_hull_cap.md), [#5](https://github.com/genishs/dh2-py-editor/issues/5)) | MAIN.EXE (서명으로 위치 탐색) | 사용자 검증 | 버튼 즉시 | 조선소 신조 내구도 상한 1~255 (기본 100) |
| **운하 (개통 / 원상복원)** ([analysis_P](analysis/analysis_P_canal_worldmap.md), [#10](https://github.com/genishs/dh2-py-editor/issues/10)) | 게임 폴더의 `WORLDMAP.LZW` (대소문자 무시) | 수에즈 실측 | 버튼 즉시 | 수에즈·파나마 운하를 각각 개통 / 원상복원 |

read-modify-write 시 `none[*]` 패딩 byte 모두 보존. 함선 두 sub-tab 은 `MAIN.EXE` 가 없으면 안내만 보이고,
운하는 `MAIN.EXE` 없이도 사용 가능하다.

#### 신조 내구도 상한

조선소에서 새 배를 만들 때 적용되는 내구도 상한(게임 기본 100)을 바꾼다.
화면 구현은 [`horiedit_py/gui/hull_cap_panel.py`](horiedit_py/gui/hull_cap_panel.py).

- **무엇을 바꾸나**: `MAIN.EXE` 안의 상한 바이트. 서명 `B9 0A 00 99 F7 F9 BA ?? 00 9A 40 4D 00 00` 으로
  위치를 찾으므로 빌드가 달라도 동작하며, 찾은 모든 위치에 같은 값(1~255)을 한 번에 적용한다.
- **백업**: 처음 적용할 때 `MAIN.EXE.beforeHullCap` 을 자동으로 만든다. [기본값 (100) 으로 입력]
  과 [백업에서 복원] 으로 되돌린다.
- 게임(DOSBox)을 끈 상태에서 적용하고, 적용 뒤 게임을 다시 실행해야 반영된다.

#### 운하 (개통 / 원상복원)

수에즈·파나마 운하를 **각각** 열고 닫는다. 한 줄에 현재 상태(`개통됨` / `원상(닫힘)` /
`알 수 없음`)와 버튼 하나(개통됨이면 `원상복원`, 닫힘이면 `개통`)가 있다.

- **사용법**: 게임(DOSBox)을 **완전히 종료** → 버튼 → 확인 창에서 내용 확인 후 승인 → 게임 실행.
- **무엇을 바꾸나**: 게임 폴더의 지도 파일 `WORLDMAP.LZW` 의 해당 운하 부분(수 바이트)만.
  압축 형식(LS11)을 풀어 고친 뒤 원래 사전·압축 방식 그대로 다시 압축하고, 다시 풀어 대조해 맞을 때만 교체한다.
- **백업**: 첫 변경 때 `WORLDMAP.LZW.canal-orig` 를 같은 폴더에 만든다(이미 있으면 덮어쓰지 않음).
  이 파일 이름을 `WORLDMAP.LZW` 로 되돌리면 완전한 원상복구다.
- **적용 범위**: 운하는 세이브가 아니라 게임 폴더의 지도 파일을 바꾸므로 **게임 폴더 단위**로 적용된다.
  세이브와 무관하게 그 게임 폴더의 **모든 세이브와 새 게임**에 똑같이 적용된다.
- **한계**
  - 운하를 **닫을 때**: 운하 안(또는 바로 근처 수로)에서 저장한 세이브를 닫은 뒤 불러오면 함대가 육지 위에 놓여 갇힐 수 있다.
    운하를 완전히 빠져나온 곳에서 저장한 뒤 닫는다 (원상복원 확인 창에도 같은 경고가 뜬다).
  - 다른 패치(예: 카페 패치본의 일부만 적용 등)로 운하 부분이 섞여 있으면 `알 수 없음` 으로 표시하고 **바꾸지 않는다**.
  - 항구에서 **[자동 이동] 항로는 운하를 쓰지 않는다**. 운하 근처까지 가서 직접 조종해 지나가야 한다.
  - 게임을 켠 채로 바꾸면 반영되지 않거나 파일을 쓰지 못할 수 있다.
  - 게임 안 통과는 수에즈만 직접 조종해 확인했다. 파나마는 지도 데이터를 카페 패치 완성본과 바이트
    단위로 대조해 확인했고, 게임 안 통과는 아직 실측하지 않았다.

> 등장공업치(요구공업치) 와 최대 내구도(lhull) 는 함선 record (analysis_G)
> 의 +0/+1 byte 임이 확정되어, [선박] 탭의 [원래 함선 정보] 에서 편집한다.
> 이전 v0.3 까지의 "등장공업치" sub-tab (슬롯 +0x06FEB / MAIN.EXE
> 0x42722, 추정) 은 위치가 잘못된 것으로 확인되어 제거되었다.

---

## 직접 Python 실행 (개발자)

```
python koukai2_editor.py
```

또는 임의 경로 지정:

```
python koukai2_editor.py "C:\Games\koukai2\KOUKAI2.DAT"
```

런타임 의존성: **Python 3.10 이상, 표준 라이브러리만** (Tkinter 포함).

---

## 빌드

Windows 환경에서 다음 중 하나를 실행하면 단일 실행파일이 만들어진다.

```
build.bat
```

또는 PowerShell:

```
.\build.ps1
```

빌드가 끝나면 `dist\koukai2_editor.exe` 가 생성된다.

빌드에는 Python 3.10 이상과 PyInstaller 가 필요하다. 스크립트가 자동으로
PyInstaller 설치 여부를 확인하고 안내한다.

GitHub Actions (`.github/workflows/release.yml`) 가 `v*` 태그 push 시 또는
`workflow_dispatch` 에서 버전을 입력해 실행 시 Windows 러너에서 빌드해
GitHub Release 에 `.zip`·`.exe`·`SHA256SUMS.txt` 를 첨부한다
(`koukai2-editor.exe` 는 winget 이 받는 `koukai2_editor.exe` 의 사본).
빌드 전에 태그와 `__version__` 이 같은지 확인하고 `tests/` 를 돌리며, 실패하면 릴리스하지 않는다.

---

## 디렉토리 구조

```
koukai2_editor.py            GUI 진입점 (KOUKAI2.DAT 자동 탐지 → run(), --remove-shortcuts)
horiedit_py/
    __init__.py              __version__
    common.py                EditorState, 구조체, 주소 상수, 정적 테이블
    shortcut.py              바탕화면 바로가기 만들기 / 찾아 지우기
    data/                    데이터 액세스 레이어 (GUI 없음)
        __init__.py            select_slot, slot_is_used, slot_init
        hero.py                주인공 능력치/자금
        person.py              인물 검색/읽기/저장
        ship.py                함대, Ship4/Ship5 (세이브 칸)
        port.py                항구 상업치/공업치/공급 수치
        game.py                MAIN.EXE Ship4/Ship5 ROM, 함선 record, 신조 내구도 상한
        canal.py               운하 개통/원상복원 (WORLDMAP.LZW 패치)
        ls11.py                LS11 압축 해제/압축
        worldmap.py            WORLDMAP 대륙 파일 구조
    gui/                     Tkinter + ttk UI
        __init__.py
        app.py                 메인 윈도우, 탭 컨테이너, 상태바
        layout.py              창 크기 대응 공용 도구 (스크롤, 창 크기, 줄바꿈)
        widget_state.py        자식 위젯 일괄 활성/비활성
        slot_select.py         상단 세이브 칸 선택(Combobox) + 정보 패널
        hero_tab.py            [주인공] 탭
        person_tab.py          [인물] 탭
        ship_tab.py            [선박] 탭: 나의 함대 / 원래 함선 정보
        port_tab.py            [항구] 탭: 상업치/공업치
        port_supply_panel.py   [항구] 탭: 공급 수치
        settings_tab.py        [게임 전체] 탭: 함선 기본 성능 / 함선 이름·모양
        hull_cap_panel.py      [게임 전체] 탭: 신조 내구도 상한
        canal_panel.py         [게임 전체] 탭: 운하
        canal_logic.py         운하 화면의 표시/버튼 결정 (위젯 없음)
        help_dialog.py         도움말 대화상자
        shortcut_ui.py         바탕화면 바로가기 묻기/안내 창
tests/                       시험 (python -m pytest tests)
scripts/release_notes.py     README 버전 항목 → GitHub 릴리스 본문
assets/
    icon.ico                 프로그램 아이콘 (Tk 창 + .exe 빌드, jws 제공)
    icon_source.png          원본 PNG (240x240)
analysis/                    원본 분석 노트
    analysis_A_*.md            영웅/인물/메뉴/IO
    analysis_B_*.md            선박/항구
    analysis_C_*.md            MAIN.EXE 함선 ROM
    analysis_D_*.md            등장공업치 후보 위치 (폐기)
    analysis_E_*.md            lhull 재분석 (폐기)
    analysis_F_*.md            Ship4/Ship5 ROM 정정
    analysis_G_*.md            함선 record 구조 확정 (kogyo / lhull)
    analysis_H_*.md            선박 가격
    analysis_I_*.md            항구 상업치/공업치
    analysis_J_*.md            항구 공급 수치
    analysis_K_*.md            동료 시스템
    analysis_M_*.md            파티 배열
    analysis_N_*.md            신조 내구도 상한
    analysis_O_*.md            항해사 카탈로그
    analysis_P_*.md            운하 / WORLDMAP
.github/workflows/release.yml  태그/dispatch 시 시험 → .exe 빌드 → Release → winget 제출
build.bat / build.ps1        로컬 빌드 스크립트
build_version_info.py        .exe 버전 리소스 생성
requirements.txt             빌드 의존성
CODE_SIGNING_POLICY.md       코드 서명 정책
LICENSE                      MIT
```

---

## 라이선스

MIT License — 자세한 사항은 [`LICENSE`](LICENSE) 참조.

게임 원본 데이터(`originalgame/`) 는 저작권 사유로 저장소에 포함하지 않는다.

---

## Special thanks to

이슈/PR/아이디어로 프로젝트에 기여해 주신 분들:

- **jws** — 프로그램 아이콘 제공 ([#1](https://github.com/genishs/dh2-py-editor/issues/1))
- **네이버 카페 「대항해시대」 글 작성자** — 수에즈·파나마 운하 패치 분석 글 ([daehangs/49651](https://cafe.naver.com/daehangs/49651)), 그림 출처 **수정가루** 님 ([daehangs/40602](https://cafe.naver.com/daehangs/40602)) ([#10](https://github.com/genishs/dh2-py-editor/issues/10))

---

## 버전 히스토리

### v0.4.27 (2026-12-25 — 배포 파일 정리)

- **프로그램 사용법과 기능은 v0.4.26 과 같다** — 이번 버전은 배포 파일을 손봤다.
- **winget 전용 파일 `koukai2-editor.exe` 추가** — `koukai2_editor.exe` 와 같은 파일의 사본으로,
    winget 이 내려받는 데 쓴다. 직접 받을 때는 지금처럼 `.zip` 이나 `koukai2_editor.exe` 를 받으면 된다.
    winget 설치·업데이트 명령과 설치되는 파일 이름은 그대로다.
- **리눅스에서도 체크섬 확인** — `SHA256SUMS.txt` 의 줄바꿈을 LF 로 바꿔 `sha256sum -c` 로 확인할 수 있다.

### v0.4.26 (2026-11-18 — 창 크기 대응 UI · 게임 전체 탭 ([#22](https://github.com/genishs/dh2-py-editor/pull/22)))

- **창 크기에 맞춰 화면이 늘고 줄어든다** — 창이 작아 내용이 다 들어가지 않으면 잘리는 대신
    스크롤이 생기고, 목록·표는 창을 키우면 같이 커지며, 저장·적용 같은 실행 버튼은 항상 아래쪽에
    보인다. 1366×768 이상의 일반 화면에 맞는다 (최소 창 크기 800×620).
- **기능 배치 정리** — [게임 설정] 탭이 **[게임 전체 (모든 세이브)]** 탭이 되었다. 안에는
    [함선 기본 성능] · [함선 이름·모양] · [신조 내구도 상한] (기존 [도구] 메뉴의 별도 창에서 이동) ·
    [운하] 가 있다. [도구] 메뉴의 항목은 이 sub-tab 으로 바로 이동한다.
    [항구 공급 수치] 는 [항구] 탭으로 옮겼다.
- **운하는 정식 기능** — 수에즈·파나마 운하 개통 / 원상복원에서 「시험 기능」 표시를 뺐다.
- **마우스 휠로 값이 바뀌지 않는다** — 숫자 입력칸과 드롭다운 위에서 휠을 굴려도 값이 바뀌지
    않는다 (실수로 값이 바뀌는 것을 막는다). 값은 화살표나 키보드로 바꾼다.

### v0.4.25 (2026-11-16 — 운하 개통/원상복원 + 바탕화면 바로가기 ([#10](https://github.com/genishs/dh2-py-editor/issues/10), [#17](https://github.com/genishs/dh2-py-editor/issues/17)))

- **운하 개통 / 원상복원 (시험 기능)** ([#10](https://github.com/genishs/dh2-py-editor/issues/10)) —
    [게임 설정] 탭의 새 [운하] 구역에서 수에즈·파나마 운하를 **각각** 열고 닫는다.
    게임(DOSBox)을 완전히 종료한 뒤 버튼을 누르고, 확인 창에서 내용을 보고 승인하면 된다.
    게임 폴더의 지도 파일(`WORLDMAP.LZW`)에서 해당 운하 부분만 바꾸며, 첫 변경 때
    원본을 `WORLDMAP.LZW.canal-orig` 로 백업한다 (이름을 되돌리면 완전한 원상복구).
    운하는 **게임 폴더 단위**로 적용되어, 그 폴더의 모든 세이브와 새 게임에 똑같이 적용된다.
    - 한계: 다른 패치로 운하 부분이 이미 섞여 있으면 `알 수 없음` 으로 표시하고 바꾸지 않는다.
        항구의 **[자동 이동] 항로는 운하를 쓰지 않는다** (운하 근처에서 직접 조종해 지나가야 한다).
        운하를 닫을 때는 운하 안에서 저장한 세이브가 있으면 함대가 육지 위에 놓여 갇힐 수 있으니,
        운하를 완전히 빠져나온 곳에서 저장한 뒤 닫는다 (확인 창에도 경고가 뜬다).
        게임 안 동작은 아직 실측 확인 전이라 시험 기능으로 둔다.
- **바탕화면 바로가기 만들기** ([#17](https://github.com/genishs/dh2-py-editor/issues/17)) —
    저장 파일을 열면 「바탕화면에 바로가기를 만들까요?」 라고 묻는다. 만들어 두면 다음부터
    터미널 없이 아이콘만 더블클릭해도 그 세이브로 바로 열린다. 「다시 묻지 않기」를 고를 수 있고,
    나중에 [도움말] ▸ [바탕화면 바로가기 만들기] 로도 만들 수 있다.
- **바로가기 제거** — winget 으로 삭제할 때는 바탕화면 아이콘까지 지워 주지 못하므로,
    **먼저** `koukai2-editor --remove-shortcuts` 로 바로가기를 지운 뒤
    `winget uninstall genishs.Koukai2Editor` 를 실행한다 (순서 중요). 이 프로그램을 가리키는
    바로가기만 지우며, [도움말] ▸ [바로가기 제거] 로도 할 수 있다.

### v0.4.20 (2026-11-16 — 릴리스 때 winget 자동 제출 + 릴리스 설명문 개편 ([#15](https://github.com/genishs/dh2-py-editor/issues/15)))

- **릴리스하면 winget 에 새 버전이 자동으로 제출된다** ([#15](https://github.com/genishs/dh2-py-editor/issues/15),
    PR #16) — 릴리스 워크플로에 winget 제출 단계를 추가했다. 이제 새 버전이
    나오면 `winget upgrade genishs.Koukai2Editor` 로 업데이트할 수 있다
    (winget 저장소의 심사·머지가 끝난 뒤부터).
- **GitHub 릴리스 설명문 개편** — 설치 안내를 winget 한 줄 우선(직접 내려받기는
    그다음)으로 바꾸고, 「프로그램을 게임 폴더에 복사」 안내(불필요한 단계)를 지웠으며,
    SignPath 를 「신청 중」으로 적던 것을 README 와 같게 「보류(가시성 요건), 재신청 예정」
    으로 바로잡았다. 이 버전 히스토리 항목이 릴리스 설명문의 「변경 사항」으로 자동
    삽입된다 (항목이 없으면 릴리스가 만들어지지 않는다).
- **README 맨 위에 「바로 시작하기」 추가** — winget 설치 → 게임 폴더로 이동 → 실행,
    세 단계를 첫 화면에서 따라 할 수 있다.
- winget 등록 완료에 맞춰 설치 방법 A 의 「심사 중」 안내를 제거.

### v0.4.19 (2026-10-30 — winget 설치 지원 준비 + 처음 사용 안내 ([#13](https://github.com/genishs/dh2-py-editor/issues/13)))

- **winget(Windows 패키지 관리자) 등록** (2026-11-03 등록 완료) —
    `winget install genishs.Koukai2Editor` 한 줄로 설치할 수 있다. winget 설치는
    브라우저 다운로드를 거치지 않으므로 Chrome Safe Browsing 차단이 아예
    발생하지 않는다. README 빠른 시작을 설치 방법 A(winget)/B(직접 다운로드)로
    2원화하고, "게임 폴더에 복사" 안내(불필요한 단계였음)를 제거 — 프로그램은
    어디에 있든 실행 후 세이브 파일만 선택하면 된다.
- **[도움말] ▸ [처음 사용 안내] 신설** — 설치(두 방법)·첫 실행·백업·주의
    사항을 초보 사용자 눈높이로 안내하는 다이얼로그. "실행과 사용이 어렵다"는
    피드백 반영.
- 코드 서명 상태 절 현행화 (SignPath Foundation 보류 — 가시성 요건, 재신청 예정).

### v0.4.18 (2026-09-05 — 이름 입력 끝 글자가 �로 깨지는 버그 수정)

- **함선명·선박명·인물 성/이름의 마지막 한글이 깨진 문자(�)로 저장되는 버그 수정**
    ([#12](https://github.com/genishs/dh2-py-editor/issues/12)) —
    `encode_kr_fixed()` 가 고정 버퍼에 맞춰 자를 때 바이트 단위로 잘라
    2바이트 EUC-KR 문자 한가운데가 잘렸다. 절단을 **문자 단위**로 바꿔
    완전한 글자만 저장되도록 수정 (넘치는 마지막 글자는 통째로 잘린다).
    예: 함선명 14바이트 칸에 `바다의별호가나` 입력 시
    이전 `바다의별호가�` → 이후 `바다의별호가`.

### v0.4.17 (2026-08-29 — 충성도 동료-only 표시 + 브라우저 다운로드 차단 완화)

- **브라우저가 다운로드를 막는 문제 완화** — Chrome 이 릴리스 `.exe` 를
    "일반적으로 다운로드되지 않는 파일" 로 경고해 받지 못한다는 제보. 원인은
    바이러스 오탐이 아니라 **코드 서명 부재 + 버전 리소스 공란** 이었다
    (Windows Defender 스캔은 통과, `Get-AuthenticodeSignature` → `NotSigned`,
    CompanyName/ProductName/FileVersion 모두 빈 값).
    - `build_version_info.py` 신규 — `__version__` 에서 버전 리소스를 생성해
      `--version-file` 로 `.exe` 에 임베드. 이제 파일 속성에 제품명·버전·
      저작권이 표시된다.
    - Release 에 **`koukai2_editor-windows.zip`** 과 `SHA256SUMS.txt` 를 함께
      게시. `.zip` 은 보통 경고 없이 받아진다.
    - README 에 [다운로드가 막힐 때](#다운로드가-막힐-때) 절 추가.
    - 근본 해결인 코드 서명을 위해 [SignPath Foundation](https://signpath.org/)
      무료 OSS 프로그램 신청 준비 — [`CODE_SIGNING_POLICY.md`](CODE_SIGNING_POLICY.md)
      작성, 릴리스 워크플로에 서명 단계를 저장소 변수로 켜지는 형태로 배선.

- **충성도는 주인공 동료일 때만 표시** — 충성도(`none1`)는 주인공 동료에게만
    의미가 있으므로, 인물의 소속이 동료(`pos` = 주인공 카탈로그 ID)인 경우에만
    [충성도] 입력칸이 보이도록 변경. 그 외(정착민/NPC/모집 가능)에는 숨김.
    `person_tab._update_loyalty_visibility()` 가 `pos` 변경/인물 로드 시 토글.
- **인물 탭 레이아웃 압축** — 소속 직접 입력 안내(3줄→1줄)와 충성도 안내
    (2줄→1줄)를 줄이고, 충성도 행을 동료일 때만 노출해 기본 창 크기(980×700)
    에서 인물 탭 전체 내용이 보이도록 정리.
- (참고) 동료 항해사 **월 급료** 편집은 별도 이슈([#10](https://github.com/genishs/dh2-py-editor/issues/10))
    로 분리. 분석 결과 급료는 세이브의 인물 레코드(50 byte)에 없고 게임 본체
    파일(MAIN.EXE)의 항해사 카탈로그에 고정 저장된 것으로 확인 — 추가 역공학 필요.

### v0.4.16 (2026-05-30 — 새 기능 소개 '다시 보지 않기' ([#7](https://github.com/genishs/dh2-py-editor/issues/7)) + 함선 기본값 초기화 ([#8](https://github.com/genishs/dh2-py-editor/issues/8)))

- **[#7] 새 기능 소개 '시작 시 열기' 체크박스** — "새 기능 소개" 창 하단에
    `프로그램 시작 시 새 기능 소개 창 열기` 체크박스 추가. 자동으로 뜬 창과
    [도움말] ▸ [새 기능 소개] 로 연 창 **모두 동일한 체크박스**를 표시하며,
    체크 상태를 게임 폴더 옆 `.dh2editor_seen` 에 저장(`1`/`0`)한다. 체크를
    끄고 닫으면 다음 실행부터 자동으로 안 뜨고, 도움말에서 다시 켜면 시작 시
    다시 뜬다. (기존 '다시 보지 않기' 의미를 '시작 시 열기' 토글로 통일.)
    (`help_dialog._show_scrolling_text` 에 `checkbox_label`/`checkbox_initial`/
    `on_close` 추가, X 버튼 닫기도 콜백 처리.)
- **[#8] 함선 '기본값으로 초기화'** — [선박] ▸ [원래 함선 정보] 에
    `이 배를 기본값으로 초기화` 버튼 추가. 게임 본체 파일(MAIN.EXE)에 저장된
    그 함선의 원본 값(성능/적재량/선원수/내구도/가격/분류/이름)으로 한 번에
    복원한다. 기존 저장 로직을 재사용해 영웅 함대로의 클램프 전파도 함께
    적용. 게임 본체 파일이 없으면 안내 후 비활성. 실수 방지 확인 다이얼로그.
- **[#9] 인물 충성도 편집** — [인물] 탭의 [소속 / 정착 항구] 영역에
    `충성도` (0~255) 입력칸 추가. Person 의 `none1` (+43) 값을 직접 편집.
    동료 등록 시 자동으로 채워지는 값(0→100)보다 사용자 입력을 우선 적용하되,
    동료/모집 가능 전환의 자동 sync 와 충돌하지 않게 처리.

### v0.4.15 (2026-05-30 — UI 개선: 용어 순화 / 안내 배너 / 새 기능 소개 / 풋터 고정 ([#6](https://github.com/genishs/dh2-py-editor/issues/6)))

이슈 [#6](https://github.com/genishs/dh2-py-editor/issues/6) 의 UI 의견 3가지를 반영.

- **어려운 용어 순화** (#6-1): 사용자에게 보이는 GUI 문자열에서 컴퓨터/구현
    용어를 일반 유저용으로 정리. 예) `MAIN.EXE` → "게임 본체 파일(MAIN.EXE)",
    `KOUKAI2.DAT`/전체 경로 → "저장 파일(KOUKAI2.DAT)" / 파일명만, "슬롯" →
    "세이브 칸", "패치 적용" → "적용", `Ship4/Ship5 ROM` → "함선 기본 성능" /
    "함선 이름·모양", `byte`/`offset`/16진수/`pos`/`catalog` 등은 숨김. 함선·칸
    번호는 0-base → 1-base 로 통일. 백업 안내는 정확성을 위해 실제 파일명을
    괄호로 병기 유지. (`help_dialog`, `hull_cap_dialog`, `settings_tab`,
    `person_tab`, `ship_tab`, `port_tab`, `slot_select`, `app`)
- **기능 발견성 향상** (#6-2):
    - 상단 **회전형 안내 배너** (`_build_notice_banner`) — 발견성이 낮은 기능
        (최대 내구도/동료 등록/도움말 등)을 8초마다 순환 안내. 닫기(×) 가능.
        "최대 내구도" 팁은 클릭 시 바로 해당 창을 연다.
    - **새 기능 소개 모달** (`show_whats_new`) — 최초 실행 및 버전업 시 1회
        자동 표시. [도움말] ▸ [새 기능 소개] 에서 언제든 다시 볼 수 있음.
        표시 기록은 게임 폴더 옆 `.dh2editor_seen` 에 마지막 본 버전을 저장.
- **풋터(상태바) 항상 표시** (#6-3): `app.py::_build()` 에서 상태바를
    notebook(expand) 보다 **먼저** pack 하여 작은 창에서도 잘리지 않게 함.
    `minsize` 580 → 640 으로 상향.
- 상태바는 전체 경로 대신 파일명만 표시 ("저장 파일: KOUKAI2.DAT | 세이브 칸: 1").

### v0.4.14 (2026-05-24 — 메뉴바 / 도움말 / 모달 다이얼로그 / 콘솔 창 제거)

v0.4.13 의 "신조 내구도 cap" sub-tab 을 시작점으로 UI 전반 정리.

- **메뉴바 신설** — 슬롯/탭과 시각·구조적으로 분리된 전역 작업 영역:
  - **파일**: 저장 / 초기화 / 종료
  - **도구**: 최대 내구도 수정...
  - **도움말**: 편집 가능한 항목... / 시험 기능 경고... / GitHub 이슈 / 버전 정보
- **최대 내구도 수정** ([#5](https://github.com/genishs/dh2-py-editor/issues/5))
  을 sub-tab → 최상위 탭 → 최종 **[도구] 메뉴의 모달 다이얼로그** 로 정착
  ([`horiedit_py/gui/hull_cap_dialog.py`](horiedit_py/gui/hull_cap_dialog.py)).
  MAIN.EXE 패치는 세이브 슬롯과 무관하므로 슬롯/저장 흐름과 완전 독립.
- **단일 Spinbox UI** — 발견된 모든 cap 위치에 같은 값 일괄 적용.
- **signature 정밀화** — `B9 0A 00 99 F7 F9 BA ?? 00 9A 40 4D 00 00`
  (IDIV by 10 인 신조 cap 만 매칭). v0.4.13 에서 false positive 였던
  `0x17525` (의미 불명, IDIV by 100) 자동 제외.
- **도움말 다이얼로그**
  ([`horiedit_py/gui/help_dialog.py`](horiedit_py/gui/help_dialog.py)):
  - [편집 가능한 항목...] — 5 탭 + 도구 메뉴 패치를 카테고리별 안내.
  - [시험 기능 / 가설 단계 경고...] — 백업 필수, 효과 미확인 영역,
    가설 byte 변경 주의 등. GitHub 이슈 바로 열기 버튼.
  - [GitHub 이슈 보기] / [버전 정보...] — 브라우저 / 저장소 링크.
- **GUI 모드 콘솔 창 제거** — PyInstaller `--console` → `--windowed`.
  `build.bat` / `build.ps1` / `.github/workflows/release.yml` 모두 변경.
  exe 실행 시 검은 cmd 창이 더 이상 안 뜨고 에디터 본창만 표시.

### v0.4.13 (2026-05-24 — 신조 내구도 cap 편집 ([#5](https://github.com/genishs/dh2-py-editor/issues/5)))

- **MAIN.EXE 의 조선소 신조 cap (기본 100) 편집** — "게임 설정" 탭의
  새 sub-tab "신조 내구도 cap".
  - signature 검색 (`F7 F9 BA ?? 00 9A 40 4D 00 00`) 으로 cap byte 위치
    자동 탐색 — 빌드별 offset 차이 흡수.
  - 각 위치별 Spinbox (1..255). 한국어 빌드에서 보통 2 곳 (`0x30893`, `0x30A20`).
  - [패치 적용] 첫 호출 시 `MAIN.EXE.beforeHullCap` 자동 백업.
  - [기본값 (100) 복원] / [백업에서 복원] 버튼.
- 사용자 검증 완료: 100 → 255 패치 → 함부르크 공업가치 3000 으로 신조 시
  청구 내구력 198 확인. 100 으로 되돌리면 cap 정상 동작.
- 새 분석: [`analysis_N_hull_cap.md`](analysis/analysis_N_hull_cap.md).

### v0.4.12 (2026-05-24 — 동료 등록 3차 핫픽스: party 배열 sync ★ 최종 fix)

- **v0.4.11 사용자 검증 결과**: pos + none2[0] + none1 + port 4 byte 를 모두
  맞춰도 게임 인물 목록에 여전히 표시 안 됨. dh2_init (pristine) vs dh2_cust
  (에디터 변환) 두 KOUKAI2.DAT 비교로 외부 배열을 발견:
  - **`slot + 0x21BE` 부터 30 byte 의 party 배열** (각 byte = person_idx, 0xFF=빈)
  - **`slot + 0x21BB` byte = remaining_slots 카운터**
  - 게임은 이 배열로부터 인물 목록 메뉴를 그린다. person.pos 만으로는 부족.
- **수정**: 인물 탭의 commit 가 pos 변경으로 동료 등록/해제가 발생하면
  party 배열에 person_idx 추가/제거 + counter 1 증감 동시 수행.
- **사용자 hex 패치 검증 완료** (Test α): dh2_cust slot 1 에서 필리·라울 의
  party 배열 슬롯을 직접 채우자 게임의 인물 목록에 정상 표시됨 → 가설 확정.
- [`analysis_M_party_array.md`](analysis/analysis_M_party_array.md) 신설,
  [`analysis_K §7`](analysis/analysis_K_companion_mechanism.md) 의
  "별도 companion list 부정" 폐기.

### v0.4.11 (2026-05-24 — 동료 등록 2차 핫픽스: none1 (loyalty) + port 자동 동기화)

- **v0.4.10 사용자 검증 결과**: pos + none2[0] 만 바꿔도 게임 인물 목록에
  여전히 표시 안 됨. 자한 사림 (정상 채용 동료) vs 필리·라울 (에디터 변환)
  byte 비교로 추가 2 byte 가 필요함을 확정:
  - `none1` (+43) = **100** ("동료 풀 안" 마커 / loyalty)
  - `port` (+45) = **0xFF** (항구에 더 이상 없음)
- **수정**: 인물 탭의 commit 가 pos 가 hero catalog / 모집 가능 (0xFE) 로
  바뀔 때 위 2 byte 도 자동 동기화. `data/person.py` 의 `set_companion`
  / `unset_companion` API 도 동일하게.
- [`analysis_K §6-3, §6-4`](analysis/analysis_K_companion_mechanism.md) 갱신.

### v0.4.10 (2026-05-23 — 동료 등록 핫픽스: none2[0] role marker 자동 동기화)

- **v0.4.9 사용자 검증 결과**: pos 만 hero catalog ID 로 바꾸면 게임이 "동료"
  로는 인식 ("제독님" 호칭) 하지만 **인물 목록 (active party 순회) 에는
  표시되지 않음**. `none2[0]` 의 role marker 도 동반 변경 필요.
- **수정**: 인물 탭의 commit 로직이 pos 변경 시 `none2[0]` 도 자동 동기화:
  - hero catalog 동료 → `0x06` (PARTY)
  - free (0xFE) / 정착민 (0xFF) → `0x00` (INACTIVE)
  - 선장 marker (`0x02`) 는 보존 (Ship1/2/3 동반 갱신 없이 demote 시
    game state 불일치 가능 — v0.4.11+ 의 별도 선장 배속 기능에서 안전 처리).
- [`analysis_K §6`](analysis/analysis_K_companion_mechanism.md) 갱신:
  none2[0] 의 역할 코드 (`0x00`/`0x02`/`0x03`/`0x06`) 및 v0.4.9 검증 결과 반영.
- `horiedit_py/data/person.py` 에 `set_companion` / `unset_companion` API 도
  none2[0] 동반 갱신하도록 보완.

### v0.4.9 (2026-05-23 — 인물 동료 등록 + 소속 디코드 표시)

- **인물 탭에 동료 등록/해제 Combobox 추가** ([`analysis_K`](analysis/analysis_K_companion_mechanism.md)).
  agent 가 사용자 save 의 slot 0 (CAT) ↔ slot 1 (JOAN) 을 cross-slot 비교한 결과,
  **`Person.pos` (byte +44) 값이 hero 의 catalog ID 와 같으면 그 hero 의 동료**
  임이 확정되었다 (★★★★★). hero ↔ catalog ID:
  - JOAN 0x00 / CAT 0x0A / OTTO 0x1E / ROPEZ 0x32 / PIET 0x28 / AL 0x14
  - 0xFE = "모집 가능 / free", 0xFF = "항구 정착민"
  - 별도 companion list 없음 — 단 1 byte 변경으로 party 동료 등록 가능.
- **"현재 소속" 디코드 라벨** — Spinbox 의 raw pos 값을 사람이 읽을 수 있게 분해:
  "카탈리나의 동료" / "(모집 가능)" / "(정착 — 마데이라, 여관(가설))" 등.
- **소속 변경 Combobox** — 안전한 옵션 (6 hero + free + port settler) 만 노출.
  raw byte 직접 입력은 기존 Spinbox 로 advanced 사용자만.
- **검색 결과 Treeview 에 "소속" 컬럼 추가** — 인물 목록을 한눈에 분류 가능.
- **술집/여관 추정 표시 (가설)** — pos == 0xFF 정착민의 `none2[1]` bit 7
  (0x80) 이 set 이면 "여관(가설)", clear 면 "술집(가설)". 미구엘 (리스본 여관) +
  필리 (마데이라 여관) 두 anchor 모두 bit 7 set 확인. 확정용 술집 anchor 미확보
  로 "(가설)" 명시. 다음 버전 (v0.4.10) 의 MAIN.EXE catalog 테이블 역공학에서
  확정 예정.

### v0.4.8 (2026-05-23 — 인물 위치/소속 편집 + 항구 공급 가설 폐기 정리)

- **인물 탭 — 소속(pos) 편집 추가.** 기존엔 `pos == 0xFF` 인 인물만 정착 항구
  편집이 가능했고, 그 외 인물 (NPC 카탈로그/주인공/사망 등) 은 위치 변경이
  불가능했다. v0.4.8 부터 **pos 자체를 Spinbox 로 직접 편집** — pos 를 255
  (`0xFF`) 로 바꾸면 정착 항구 콤보가 즉시 활성화되어 해당 인물을 임의 항구로
  옮길 수 있다. 인물 #0..#5 (주인공) 의 pos 는 게임 진행 상태를 의미하므로
  변경 비권장 (UI 에 경고).
- **항구 공급 수치 sub-tab 의 라벨/경고 보정** — v0.4.6 에서 "항구 공급
  수치 (물가)" 로 추가되었던 sub-tab 을 **"항구 공급 수치 (효과 미확인)"** 로
  변경. 사용자 게임 내 검증 (이슈 #4) 결과 byte 변경이 시장 가격에
  즉시적인 영향을 주지 않음을 확정.
- **분석 문서 갱신**:
  - [`analysis_J §7`](analysis/analysis_J_port_supply.md) — supply→가격 가설 폐기
    + 1달 후 byte 자동 갱신 확인 + 평균물가 % 가 매월 1일에만 변동한다는
    사용자 단서 + agent 가 130 ports × 37 byte 전수 검색에서 0x67 (=103)
    한 번도 발견 못 함 등을 새 섹션으로 정리.
  - [`analysis_I §7`](analysis/analysis_I_port_economy.md) — port record 의
    +8..+13 6 byte 가 **6 faction 별 지배국 충성도** 임을 통계 분석으로 확정.
    포르투갈 (+8) / 스페인 (+9) / 잉글랜드 (+11) / 네덜란드 (+13) 매핑 확인,
    +10/+12 는 미확정. 차후 "항구 지배국" 신규 편집 sub-tab 후보.
- 이슈 [#4](https://github.com/genishs/dh2-py-editor/issues/4) 는 사용자 검증
  결과를 반영한 진행 코멘트 게시. 가격 직접 편집은 derived 메커닉 +
  매월 1일 트리거 라는 점이 확인됨 — 현 시점 close 보류 (직접 입력 UI 는
  MAIN.EXE 디스어셈 없이는 불가).

### v0.4.7 (2026-05-12 — 프로젝트 작업 규칙 등재 (CLAUDE.md))

- **CLAUDE.md 신설** — 본 저장소에서 작업하는 AI 에이전트 (또는 협업자) 가
  가장 먼저 읽어야 할 작업 규칙을 한 파일로 정리:
  - 이슈 close 시 6 섹션 상세 코멘트 (보고된 현상 / 예상 원인 / 검토 결과 /
    수정 진행 / 테스트 / 해결된·남겨진 사항) 필수, 사용자 검증 미완료 시 close 금지.
  - 릴리스 cadence (변경 즉시 패치 태그) + `__version__` bump 절차.
  - 기여자 마커 `!!!name!!!` 처리 규칙.
  - 분석 문서 / 탐색 스크립트 명명 규칙.
- 이슈 #4 (물가) reopen — 사용자 게임 내 검증 대기 중.
- 기존 close 된 #1 / #2 / #3 에 retroactive 6-section 상세 코멘트 보강.

### v0.4.6 (2026-05-12 — 항구 공급 수치 (물가 영향) 편집 ([#4](https://github.com/genishs/dh2-py-editor/issues/4)) + 타이틀 버전 표시 수정)

- **항구 공급 수치 편집** ([`analysis_J`](analysis/analysis_J_port_supply.md)) —
  record 의 `+14..+23` 10 byte 는 무역품 슬롯 10개의 공급 수치. 표준 항구
  (idx 0..99) 는 ASCII digit/dot 인코딩: `'.'` (empty), `'/'` 공급 0,
  `'0'..'9'` 공급 1..10. 공급이 낮을수록 게임 표시 가격 상승.
- **시험 기능 분류** — 본 편집은 [게임 설정] 탭의 sub-tab "항구 공급 수치
  (물가)" 로 추가됨. 가격이 base × supply 로 derived 되는 메커닉이라
  사용자는 정확한 가격 입력이 아닌 공급 byte 직접 편집. 가격 직접 편집은
  base price + 공식 역공학 후 별도 분석에서 추가 예정.
- **시험 기능 경고 강화** — [게임 설정] 탭 상단 경고를 게임 실행 오류 가능성을
  명시하도록 수정. KOUKAI2.DAT + MAIN.EXE 백업 강조.
- **타이틀 버전 표시 수정** — 그동안 하드코딩으로 "Ver 0.1" 만 나오던 윈도우
  타이틀이 실제 릴리스 버전 (`horiedit_py.__version__`) 을 표시.

### v0.4.5 (2026-05-12 — README 주의사항 정리 + 항구 탭 문서화)

- **알려진 주의사항** 섹션을 README 상단 (빠른 시작 직후) 에 추가. 리스본
  상업치 편집 caveat 을 강조.
- **항구 탭** 기능 설명을 ## 기능 섹션에 정식 등재 (그동안 버전 히스토리에만 있었음).
- UI 개요 ASCII 다이어그램에 "항구" 탭 추가.
- 이슈 #2 close.

### v0.4.4 (2026-05-12 — CI Node.js 24 액션 업그레이드 ([#3](https://github.com/genishs/dh2-py-editor/issues/3)))

- **GitHub Actions 워크플로** — 2026-06-02 부터 강제되는 Node.js 24 런타임
  대비. 사용 액션 메이저 버전 업:
  - `actions/checkout@v4` → `@v6`
  - `actions/setup-python@v5` → `@v6`
  - `actions/upload-artifact@v4` → `@v7`
  - `actions/download-artifact@v4` → `@v8`
  - `softprops/action-gh-release@v2` → `@v3`
- 결과 `.exe` 는 v0.4.3 과 기능 동일 (CI maintenance only).

### v0.4.3 (2026-05-12 — 항구 상업치/공업치 편집 ([#2](https://github.com/genishs/dh2-py-editor/issues/2)))

- **항구 경제 테이블 발견** ([`analysis_I`](analysis/analysis_I_port_economy.md)) —
  slot 내 `0x5DE3` 시작, 130 항구 × 37 byte stride. commerce u16 LE @ +0,
  industry u16 LE @ +4 확정 (사용자 anchor 4개 100% 일치).
- **항구 탭 신설** — 130 항구 Treeview + 상업치/공업치 Spinbox (0..65535).
  슬롯별 동적 편집. dirty/commit/revert/reload 통합.
- **caveat** — port[0] (리스본) 의 commerce u16 영역이 port[129] (페어웰) 의
  none[5] 후반부와 4 byte overlap. 극단값 편집 시 지도 좌표 영향 가능.
  편집 전 백업 권장.
- **물가 후보 (+14..+23)** 는 다음 버전에서 확정 후 추가 예정.

### v0.4.2 (2026-05-12 — 프로그램 아이콘 추가)

- **프로그램 아이콘** ([#1](https://github.com/genishs/dh2-py-editor/issues/1), jws 제공) —
  `assets/icon.ico` (16/24/32/48/64/128/240 multi-size). PyInstaller `--icon`
  으로 `.exe` 에 임베드, `--add-data` 로 onefile 빌드 런타임에 추출되어
  Tk 창 `iconbitmap` 도 적용. dev / frozen 양쪽에서 `_MEIPASS` 또는
  프로젝트 루트 자동 해석.
- **README** — "Special thanks to" 섹션 신설. 이슈/PR 기여자 누적.

### v0.4.1 (2026-05-10 — 용어 정리 + 선박 가격/분류 + UI 개선)

- **선박 가격 + 분류 위치 확정** ([`analysis_H`](analysis/analysis_H_ship_price.md)) —
  record `+10..+11` (u16 LE × 10) = 가격, `+9` (u8 0..5) = 선박 분류.
  사용자 5-point 검증 100% 일치. record 12 byte 의 `none[3]` 영역이
  완전히 해소되어 모든 byte 가 의미 있음.
- **선박 가격 편집 추가** — "원래 함선 정보" 폼에 0..655,350 (10단위)
  Spinbox. 발사선 1,200 / 다우 1,800 / 지벡 44,000 / 십 320,000 /
  철갑선 140,000 등 25개 함선 가격 편집.
- **선박 분류 표시 (read-only)** — 다음 버전에서 편집 가능 예정.
- **슬롯 선택 UI** — 10개 라디오 → ttk.Combobox 로 변환 (공간 절약),
  정보 패널 가로 폭 확대, 라벨 "메모"→"항해날짜", "항구"→"현재위치".
- **주인공 탭** — "무역 명성" → "교역 명성", 명성 3종 검증 0..50,000.
  친밀도 그룹 라벨 → "각 나라와의 관계", -100..+100 검증.
- **인물 탭** — 능력치 "공구"→"용기", "행운"→"운명". 능력 비트
  "점술"→"교섭", "구급"→"포술", "검술메뉴"→"측량".
- **선박 탭 / 나의 함대** — 11개 라벨 게임 용어로 통일:
  "현재 선원수 / 현재·최대 내구력 / 현재 선회력 / 현재 추진력 /
  현재 포문수 / 최대 적재량 / 최대 선원수 / 최대 포문수 /
  선수상 / 함선종류".
- **게임 설정 탭** — 시험 기능 경고 라벨 추가.

### v0.3.1 (예정 — 함선 record 구조 발견)

- **함선 record 구조 확정** (analysis_G) — horiedit.h 의 ship4_addr (0x5291)
  가 off-by-2 였음을 발견. 실제 record 시작은 0x528F (슬롯) / 0x0407D8
  (MAIN.EXE), 12 byte × 25 구조. 첫 두 byte 는 [요구공업치][최대내구도]
  로 horiedit 가 다루지 않던 영역.
- **선박 탭 / 원래 함선 정보** 폼에 등장공업치 + 최대 내구도 항목 추가.
  이전 추정 위치 (0x424AE / 0x4252A / 0x42722 / 0x06FEB) 들은 모두 폐기.
- **게임 설정 탭** 의 등장공업치 sub-tab 제거 (위치가 잘못되었음).

### v0.3.0 (2026-05-10 — GUI 전환 완료)

- **Tkinter + ttk GUI 전환** — 콘솔 메뉴를 폐지하고 단일 윈도우 + 탭
  구조로 전면 전환.
  - 상단: 슬롯 선택 라디오 (10개, 빈 슬롯 비활성)
  - 탭: **주인공 / 인물 / 선박 / 게임 설정** (4개 모두 구현)
  - 하단: 상태바 (파일 경로, 슬롯, 주인공 표시)
- **데이터 레이어 분리** — `horiedit_py/data/` 패키지 신설. UI 비의존
  순수 함수형 인터페이스로 향후 다른 프론트엔드(웹 등) 재사용 가능.
- **인물 탭** — 부분 일치 검색 + Treeview + 능력치/경험치/비트필드/항구
  편집.
- **선박 탭** — sub-Notebook 으로 영웅 함대(13항목 + 클램프 체인) 와
  함선 종류 25종 템플릿(7항목, 한도 변경 시 함대 자동 클램프 전파) 분리.
- **게임 설정 탭** — sub-Notebook 으로 Ship4 ROM (확정) / Ship5 ROM
  (확정) / 등장공업치 (추정, MAIN.EXE 동기 옵션) 분리.
- **lhull 메뉴 제거** — 분석 결과 단일 ROM 테이블이 존재하지 않을 가능성이
  매우 높음을 확인. v0.2 의 잘못된 추정(`0x424AE`) 편집을 더 이상 노출하지
  않음 ([`analysis/analysis_E_lhull_table.md`](analysis/analysis_E_lhull_table.md)).
- **콘솔 모듈 제거** — `hero_person.py`, `ship_data.py`, `game_settings.py`
  삭제.
- **버전 표시** "Ver 1.4 (Python)" → "Ver 0.1"
- **Release workflow** `workflow_dispatch` 에 `version` 입력 받아 임의 태그로
  release 생성 가능.
- **자동 탐지 실패 시** GUI 파일 선택 대화상자.

### v0.2.0 (2026-05-10)

- **`org_ship_edit` 에 "신조 시 최대 내구도" 항목 추가** — MAIN.EXE 의
  lhull 테이블(추정 위치 0x424AE) 직접 편집. *(주: v0.3 분석에서 이 추정이
  잘못된 것으로 확인되어 v0.3 부터 제거됨)*
- **`org_ship_edit` 메뉴 재배치 + 표시명 정비**
  - 새 순서: 배이름 → 추진력 → 선회력 → 최대 내구도 → 최대 적재량 →
    최대 승무원 → 필요 승무원 → 최대 무기수
  - 표시명: "최대 돛" → "추진력", "최대 회전력" → "선회력"

### v0.1.0 (2026-05-10)

초기 릴리스.

- **분석** — `horiedit.c` 를 영웅/인물/메뉴(파트 A)와 선박/항구(파트 B)로
  나누어 정밀 명세화. 별도로 MAIN.EXE 의 함선 신조 데이터 위치(파트 C)
  분석.
- **horiedit 기능 100% 호환 재구현** — 영웅 능력치, 인물, 함대, 원본 선박
  템플릿 편집의 모든 메뉴와 클램프 체인 보존.
- **MAIN.EXE 함선 신조 데이터 편집** (`game_settings.py` 4개 메뉴)
  - 항구 공업 수치 요건 (추정), 신조 시 최대 내구도 (추정), Ship4 ROM
    (확정), Ship5 ROM (확정)
- **단일 실행파일 빌드** — PyInstaller `--onefile` 로 8.2 MB `.exe`. 현재
  작업 디렉토리/실행파일 폴더에서 KOUKAI2.DAT 자동 탐지.
- **GitHub Actions 자동 릴리스** — `v*` 태그 push 시 Windows .exe 빌드 후
  Release 생성.
