# 독택 거래 설정 (DogtagTradeSettings)

**파일 경로:** `$profile:EnhancedDogtag\Config\DogtagTradeSettings.json`

## 기본 설정 항목

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `Enabled` | bool | true | 독택 거래 시스템 전체 활성화 (1=켜기, 0=끄기) |
| `UseDateRange` | bool | false | 날짜 범위 사용 여부 |
| `UseWeekendOnly` | bool | false | 주말에만 거래 가능 여부 |
| `StartDate` | string | "" | 거래 시작일 (YYYY/MM/DD) |
| `EndDate` | string | "" | 거래 종료일 (YYYY/MM/DD) |
| `TimeZone` | string | "UTC" | 시간대 (예: KST, UTC) |
| `IncludeAttachmentsPrice` | bool | false | 부착물 가격을 독택 수에 포함 여부 |

## 설정 예시

```json
{
  "Version": 8,
  "Enabled": true,
  "UseDateRange": false,
  "UseWeekendOnly": false,
  "StartDate": "",
  "EndDate": "",
  "TimeZone": "UTC",
  "IncludeAttachmentsPrice": false,
  "TradeConditions": {
    "Enabled": 1,
    "PlayerDogtag": { ... },
    "AIDogtag": { ... }
  }
}
```

---

## 모드 매니저에서 설정

SMPZ Mod Manager가 설치되어 있다면, 게임 내에서 **관리자 권한**으로 독택 거래 설정을 GUI로 변경할 수 있습니다.

[거래 조건 (TradeConditions) →](TradeConditions)