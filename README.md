# DUNE ARMORY TYCOON — Roblox Studio 게임 프로젝트

**버전:** 1.1.0 (정적 구문/구조 검증 완료, Studio 실플레이 검증 전 베타)

Roblox Studio에서 열 수 있는 `.rbxlx` 플레이스, Luau 소스 4개, Command Bar 재설치 스크립트, Rojo 설정을 제공합니다. 변경사항은 `RELEASE_NOTES_V1_1_KO.md`를 참고하세요.

> **검증 상태:** 소스 문법을 Lua 5.4 파서로 점검(Luau의 복합 대입은 변환 후 검사), XML을 파싱하고 포함된 스크립트를 원본과 대조했습니다. Roblox Studio에서 직접 열거나 Play/멀티플레이 테스트를 실행한 것은 아닙니다. 실행 호환성, 오류 없음, 그래픽 퀄리티를 보장할 수는 없습니다.

## 1. 시작하기 (Mac / Windows)

1. **Roblox Studio**를 실행합니다.
2. **File → Open from File…** 메뉴에서 `DuneArmoryTycoon.rbxlx` 파일을 엽니다.
3. 상단 **Play**를 누릅니다. 사막 환경과 4개의 군수 기지가 구성되고, 왼쪽 전술 메뉴가 나타납니다.
4. 플레이어에게 기지가 하나 배정됩니다. **FACTORY**에서 `업그레이드 구매`를 눌러 건설을 시작합니다.
5. **ARMORY**에서 부대 장비를 선택하고 출고합니다. **WAR ROOM**에서 알파/브라보/찰리/델타/오메가 중 공격할 유전을 선택합니다.
6. 거점 점령으로 원유를 확보하고 `전량 출하`로 판매해 공장과 부대를 증강합니다.

### 60단계 건축 상태를 즉시 시험하는 방법

Studio의 **Play** 상태에서 `06 INTEL / 안내` 탭으로 이동하면 **STUDIO ONLY: 전체 60단계 건설 및 자금 지급** 버튼이 있습니다. 클릭 시 해당 플레이어의 공장에 60개 건설물이 생성되고 테스트용 자금이 지급됩니다. **실제 Roblox 서버에서는 작동하지 않습니다.**

### 직접 PvP

자신의 기지 밖에서 화면의 다른 UI를 누르는 중이 아닐 때 **마우스 왼쪽 클릭**으로 지휘관 기본 사격을 합니다. 서버에서 발사 거리·속도·피해 및 기지 안전 구역을 검증합니다. AI 부대도 다른 플레이어와 상대 부대와 교전합니다. v1.1에서 전술 명령 3종, 대형 3종, 병과 프리셋 3개와 반복 계약 4종을 추가했습니다.

## 2. 기능 구성

| 계통 | 현재 구현 | 설명 |
|---|---|---|
| 공장 | 60개 업그레이드 + 후속 연구 500레벨 / 6개 생산동 | 10단계마다 새로운 생산동이 생기며 업그레이드별로 설비가 추가됨 |
| 현금 경제 | 자동 수익 | 시작 현금 $2,400, 기초 $18/초, 업그레이드마다 수익 증가 |
| 원유 경제 | 5개 거점, 원유 자동 채굴/판매 | ALPHA/BRAVO +3, CHARLIE/DELTA +4, OMEGA +8배럴/초 |
| 병과 | 4기체 × 8무기 × 4방호 × 4지원 | 장비별 구입 금액 및 건설 해금 조건에 따라 부대 편성 |
| 병력 | 자체 생산, 용병 계약 | 용병은 +65% 가격, 전투 성능 보너스 |
| AI | 자동 행군/교전/거점 점령 | 병력 대상과 플레이어 대상 서버 계산 |
| 방어 | 기지 보호 구역 | 기지 내부 플레이어 PvP 데미지 방지 |
| 전략 폭발물 | 전술 공습, 전략 핵 타격 | 게임 내 재화/공습권을 소모하는 가상 공격 연출 |
| 유료 상품 | 패스 2개, 개발자 상품 3개 | 기본 코드 포함, 실제 상품 ID는 별도로 등록 필요 |
| 데이터 저장 | 현금·원유·건축·처치·공습권 | DataStore 기반, Studio 테스트 시 권한 설정 필요 |
| 그래픽 | 사막·공장 3D Procedural Part | 조명/안개/오일펌프/생산 설비/탱크와 병사 형상 |

> 서버당 공장은 **최대 4개**입니다. 그 이상 유저가 접속하면 기지 부족 메시지와 함께 접속이 거부됩니다. 점령 정보/실시간 병력은 서버 세션을 종료하면 초기화됩니다.

## 3. 영구 저장을 켜는 방법

1. 본 프로젝트를 **별도의 Roblox 테스트 경험(Experience)** 으로 먼저 게시합니다.
2. Studio에서 **File → Experience Settings → Security**의 **Enable Studio Access to API Services** 설정을 활성화합니다.
3. 로블록스 실제 운영 경험의 데이터와 테스트용 데이터를 혼동하지 않도록 반드시 별도 테스트 경험을 활용합니다.
4. Roblox Studio의 Output에서 `[Dune] DataStore unavailable` 메시지가 없는지 확인합니다.
5. 게임을 종료하고 다시 열어 현금·건설 단계·원유가 유지되는지 확인합니다.

참고: https://create.roblox.com/docs/cloud-services/data-stores

## 4. 로벅스 결제 상품 등록 — 꼭 해야 하는 설정

`ReplicatedStorage → Shared → Config`에 다음 상품 ID 5개가 기본값 `0`으로 들어 있습니다. 현재는 의도적으로 구매가 비활성화된 상태입니다. **가짜 상품 ID를 넣어두지 않았습니다.**

| 종류 | Config 이름 | 지급/우위 |
|---|---|---|
| Game Pass | DOUBLE_PRODUCTION | 영구 공장 수익 2배 |
| Game Pass | ELITE_LOGISTICS | 동시 출격 +4 |
| Developer Product | CASH_SUPPLY | 게임머니 $25,000 |
| Developer Product | OIL_SUPPLY | 원유 750배럴 |
| Developer Product | AIRSTRIKE_TOKENS | 전술 공습권 3개 |

1. Creator Dashboard에서 이 게임을 선택하고 **Monetization**에서 Game Pass 2개, Developer Product 3개를 만들고, 본인에게 적절한 판매가(로벅스)를 지정합니다.
2. 발급된 숫자 ID를 `Config.PASSES` / `Config.PRODUCTS`의 각 `0` 자리에 붙여 넣습니다. **게임패스 ID와 개발자 상품 ID는 서로 다릅니다.**
3. 실제 공개 서버에서 소액 테스트 구매를 수행하고 중복 지급/실패 시 재처리를 확인해야 합니다.
4. 개발자 상품 지급은 `MarketplaceService.ProcessReceipt`에서만 처리하도록 만들었습니다. 클라이언트 메시지에 의한 임의 보상은 구현하지 않았습니다.
5. 구매 화면에 최종 가격이 표시됩니다. 현재 게임 UI는 가격을 임의로 표시하지 않습니다. 확률형 유료 보상은 없습니다.

참고: https://create.roblox.com/docs/production/monetization/developer-products

## 5. 고품질 외부 모델로 교체하기

이 빌드는 저작권 또는 보안 이력을 알 수 없는 Creator Store 모델을 자동으로 설치하지 않습니다. **로블록스 Creator Store에서 사용 권한이 있는 모델을 직접 고른 다음, 스크립트를 확인하고 아래 이름으로 배치**할 수 있습니다.

Studio Explorer에 `ServerStorage` → 새 `Folder` → 이름 `DunePrefabs`를 생성합니다. 다음은 선택적 모델 이름입니다.

| Prefab 이름 | 교체 대상 |
|---|---|
| `Infantry` | 보병 3D 형상 |
| `Truck` | 수송트럭 |
| `APC` | 장갑차 |
| `Tank` | 전차 |
| `OilPump` | 유전 석유 펌프 장비 |
| `Machine_T1` | 기초시설 설비 |
| `Machine_T2` | 화기 생산동 설비 |
| `Machine_T3` | 방호 장비 설비 |
| `Machine_T4` | 기갑 생산 설비 |
| `Machine_T5` | 병영 지휘/훈련 설비 |
| `Machine_T6` | 전략 시설 설비 |

모델은 `Model` 형식이어야 하고, 적어도 하나의 `BasePart` / `MeshPart`가 포함되어야 합니다. 코드가 삽입할 때 이 모델을 복제해 구형 형상 대신 사용합니다. 복제된 모델의 Script/LocalScript/ModuleScript는 제거합니다. 배경/팩토리/부대 모델의 피벗과 스케일은 선택한 모델에 맞게 조정해야 할 수 있습니다. 외부 모델의 애니메이션과 본 스크립트는 자동 통합되지 않습니다.

최종 출시 전 권장: 퀄리티 좋은 자체 건축 MeshParts와 금속/모래 PBR 소재, 리깅된 보병 모델+걷기/사격 애니메이션, 차륜/포탑 이펙트, 오일펌프 구동 애니메이션, HUD 최적화.

## 6. 개발자가 수정할 파일

```text
DUNE_ARMORY_TYCOON/
├── DuneArmoryTycoon.rbxlx      ← Roblox Studio 실행 프로젝트
├── INSTALL_COMMAND_BAR.lua     ← 파일 열기 실패 시 설치 대체 스크립트
├── default.project.json       ← Rojo 개발용
├── src/
│   ├── ReplicatedStorage/Shared/Config.lua
│   ├── ServerScriptService/Game.server.lua
│   ├── ServerScriptService/World.lua
│   └── StarterPlayer/StarterPlayerScripts/Client.client.lua
├── README_KO.md
├── QA_STUDIO_COMMAND_BAR.lua ← Studio 기본 점검 스크립트
├── RELEASE_NOTES_V1_1_KO.md ← v1.1 개선사항과 알려진 한계
├── TEST_CHECKLIST.md
└── build_project.py
```

Rojo를 사용한다면 `rojo serve default.project.json`으로 Studio와 소스를 연동할 수 있습니다(Rojo 및 플러그인 별도 설치 필요).

### `rbxlx`가 Studio에서 열리지 않는 경우

1. 새 Baseplate 프로젝트를 엽니다.
2. **View → Command Bar**를 엽니다.
3. `INSTALL_COMMAND_BAR.lua` 파일 내용을 **전체 복사하여 Command Bar**에 붙여넣고 실행합니다.
4. Explorer에 `ReplicatedStorage.Shared.Config`, `ServerScriptService.Game`, `ServerScriptService.World`, `StarterPlayer.StarterPlayerScripts.Client`가 설치되었는지 확인합니다.
5. **Play**를 누른 뒤 Save to File로 저장합니다.

Command Bar에서 Source 수정 권한이 막히는 환경이라면 `src`의 네 소스를 각각 Studio Explorer에 맞는 위치/스크립트 종류로 붙여 넣습니다.

## 7. 주의 및 미구현 사항

- **스튜디오에서 직접 플레이 검증되지 않았습니다.** 첫 실행에서 오류가 날 경우 Output 로그를 기반으로 수정해야 합니다.
- **고품질 외부 MeshPart 모델은 번들에 포함되어 있지 않습니다.** 현재 3D는 본 스크립트가 만드는 Part 기반 절차적 모델이며 최종 아트 퀄리티는 아직 아닙니다.
- 병력/차량은 AI 전투 유닛으로 작동합니다. **플레이어의 직접 차량 탑승/운전은 미구현**입니다.
- 로블록스 NPC R6/R15 애니메이션과 정교한 전술 AI, 차량 충돌 물리, 파괴 가능한 공장, 애니메이션 제작 설비 등은 미구현입니다.
- 동기화와 DataStore 경쟁 상황, 결제 영수증 재처리, 4인 네트워크 부하, 모바일 화면은 별도 테스트가 필요합니다.
- 핵탄두는 게임의 가상 광역 공격 연출입니다. 물리적 파괴/실물 무기 제조 정보는 없습니다.

**핵심 우선순위:** Studio 실제 동작 확인 → 버그 수정 → 모델·애니메이션 교체 → PvP 밸런스/장기 플레이 테스트 → Roblox 상품 등록 → 공개 테스트.

## 8. v1.1 추가 기능 요약

WAR ROOM에는 클릭 가능한 전술 지도가 있고, `ATTACK`(공격), `DEFEND`(거점 방어), `REGROUP`(기지 재집결) 및 세 가지 부대 대형 명령을 선택할 수 있습니다. ARMORY에서는 병과 프리셋 3개를 저장·불러올 수 있습니다. `CONTRACTS` 메뉴에서 생산·원유 수출·거점 점령·격파 실적에 따른 반복 보상을 받을 수 있습니다. 공장 60단계를 마치면 연구 레벨(최대 500)을 추가로 올려 생산 효율을 증폭시킵니다.

자세한 변경 내역 및 검증 한계는 `RELEASE_NOTES_V1_1_KO.md`, 테스트 시나리오는 `TEST_CHECKLIST.md`를 확인하세요.
