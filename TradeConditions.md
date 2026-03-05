# 거래 조건 (TradeConditions)

`DogtagTradeSettings.json` 내부의 `TradeConditions` 섹션으로, **전역 거래 조건**을 정의합니다.

## 구조

```json
{
  "TradeConditions": {
    "Enabled": 1,
    "PlayerDogtag": {
      "Enabled": true,
      "NeedDeathWishDogtag": 0,
      "RequireSelfKill": 1,
      "RequireAny": 0,
      "AllowSuicideDogtag": 0
    },
    "AIDogtag": {
      "Enabled": true,
      "RequireSelfKill": 1,
      "RequireAny": 0
    }
  }
}
```

---

## Enabled (전역)

| 값 | 설명 |
|----|------|
| 1 | 전역 거래 조건 활성화. 모든 아이템에 이 조건 적용 (단, 아이템별 조건이 있으면 해당 아이템은 제외) |
| 0 | 전역 거래 조건 비활성화. 아이템 json에 `ItemTradeConditions.Enabled=1`인 경우에만 거래 가능 |

> **거래 가능 조건:** 전역 `Enabled` 또는 아이템 `ItemTradeConditions.Enabled` 둘 중 둘 다 0이면 거래 불가 → "Trade Fail" 알림

---

## PlayerDogtag (플레이어 독택)

| 항목 | 타입 | 설명 |
|------|------|------|
| `Enabled` | bool | 플레이어 독택으로 거래 허용 (1=허용, 0=미허용) |
| `NeedDeathWishDogtag` | bool | Death Wish 독택만 허용 (1=Death Wish만, 0=일반 플레이어 독택 포함) |
| `RequireSelfKill` | bool | 본인이 직접 죽인 독택만 허용 (1=본인 킬만, 0=누가 죽였든 허용) |
| `RequireAny` | bool | (미사용) |
| `AllowSuicideDogtag` | bool | 자살로 얻은 독택 허용 (1=허용, 0=제외) |

---

## AIDogtag (AI 독택)

| 항목 | 타입 | 설명 |
|------|------|------|
| `Enabled` | bool | AI 독택으로 거래 허용 (1=허용, 0=미허용) |
| `RequireSelfKill` | bool | 본인이 직접 죽인 AI 독택만 허용 (1=본인 킬만, 0=누가 죽였든 허용) |
| `RequireAny` | bool | (미사용) |

---

## 조건 적용 우선순위

| 전역 Enabled | 아이템 ItemTradeConditions.Enabled | 적용되는 조건 |
|--------------|-----------------------------------|----------------|
| 1 | 0 | 전역 TradeConditions |
| 0 | 1 | 아이템 ItemTradeConditions |
| 1 | 1 | 아이템 ItemTradeConditions |
| 0 | 0 | 거래 불가 (TRADE_FAIL) |

[아이템별 거래 조건 →](ItemTradeConditions)