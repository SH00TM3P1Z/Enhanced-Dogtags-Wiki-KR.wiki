# AI 독택 설정 (AIDogtagSettings)

**파일 경로:** `$profile:EnhancedDogtag\Config\AIDogtagSettings.json`

AI(좀비, 확장 AI 등)가 독택을 소지할 수 있는지, AI 독택을 루팅할 수 있는지를 제어하는 설정 파일입니다.

---

## 설정 항목

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `Version` | int | 2 | 설정 버전 (수정 권장하지 않음) |
| `AIDogtagEnabled` | bool | true | AI 독택 기능 활성화 (AI가 독택을 소지할 수 있는지) |
| `AIDogtagLootingEnabled` | bool | true | AI 독택 루팅 허용 (AI 사체에서 독택을 루팅할 수 있는지) |

---

## 설정 예시

```json
{
  "Version": 2,
  "AIDogtagEnabled": true,
  "AIDogtagLootingEnabled": true
}
```

---

## DogtagSettings와의 관계

| 파일 | 용도 |
|------|------|
| **DogtagSettings.json** | 플레이어 독택 기본 동작 (루팅, Death Wish 등) |
| **AIDogtagSettings.json** | AI 독택 동작 (AI 소지/루팅 허용) |

AI 독택은 거래 시스템에서 사용 가능합니다. [거래 조건 (TradeConditions)](TradeConditions)의 `AIDogtag` 설정과 함께 사용됩니다.

[독택 기본 설정 →](DogtagSettings)