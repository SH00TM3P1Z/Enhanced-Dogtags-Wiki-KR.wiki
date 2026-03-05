# 거래 아이템 목록

**폴더 경로:** `$profile:EnhancedDogtag\Config\Category\`

## 폴더 구조

```
Config/
└── Category/
    ├── Weapons/          ← 카테고리 폴더
    │   ├── Rifles.json   ← 서브카테고리 JSON
    │   └── Pistols.json
    ├── Gear/
    │   └── Backpacks.json
    └── ...
```

## 아이템 JSON 구조

각 JSON 파일은 **배열** 형태입니다.

```json
[
  {
    "ItemClassName": "AKM",
    "CustomName": "",
    "NeedDogtagAmount": 5,
    "Attachments": [],
    "ItemTradeConditions": { ... }
  },
  {
    "ItemClassName": "M4A1",
    "CustomName": "Death Wish Rifle",
    "NeedDogtagAmount": 10,
    "Attachments": [],
    "ItemTradeConditions": { ... }
  }
]
```

---

## 항목 설명

| 항목 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `ItemClassName` | string | ✓ | DayZ 아이템 클래스명 (예: AKM, M4A1) |
| `CustomName` | string | | 표시 이름 (비우면 게임 기본 이름 사용) |
| `NeedDogtagAmount` | int | ✓ | 거래에 필요한 독택 개수 |
| `Attachments` | array | | 부착물 목록 (선택) |
| `ItemTradeConditions` | object | | 아이템별 거래 조건 (선택) |

---

## Attachments 예시

```json
"Attachments": [
  {
    "ItemClassName": "AK_RailHndguard",
    "Attachments": []
  }
]
```

---

## 참고

- **카테고리/서브카테고리** 이름은 폴더명과 JSON 파일명(확장자 제외)으로 결정됩니다.
- `ItemTradeConditions`가 없거나 `Enabled: 0`이면 전역 `TradeConditions`를 사용합니다.