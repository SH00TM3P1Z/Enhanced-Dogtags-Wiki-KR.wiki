# 독택 라이프타임 데이터 (DogtagLifetime.json)

**파일 경로:** `$profile:EnhancedDogtag\Data\DogtagLifetime.json`

플레이어별 독택 생존 시간, 킬 수, Death Wish 레벨 등을 **서버가 자동으로 저장**하는 데이터 파일입니다. 설정 파일이 아니라 **런타임 데이터**이므로 수동 편집을 권장하지 않습니다.

---

## 용도

- **Death Wish 유지:** `KeepDeathWishOnDeath`가 켜져 있을 때, 사망 시 Death Wish 레벨을 다음 리스폰에 복원
- **킬 카운트 유지:** `KeepKillCountsOnDeath`가 켜져 있을 때, 사망 시 플레이어/AI 킬 수를 새 독택에 반영
- 플레이어 사망 시 생성되는 독택에 이전 데이터를 적용

---

## JSON 구조

```json
{
  "PlayerEntries": [
    {
      "PlayerName": "PlayerName",
      "PlayerId": "76561198xxxxxxxx",
      "LifetimeSeconds": 3600,
      "TagType": "SMPZ_Dogtag_DeathWish_2",
      "BloodType": "O+",
      "PlayerKillCount": 5,
      "AIKillCount": 12,
      "LastUpdateTime": "2025-3-5 14:30:00"
    }
  ]
}
```

---

## PlayerEntries 항목 설명

| 항목 | 타입 | 설명 |
|------|------|------|
| `PlayerName` | string | 플레이어 이름 |
| `PlayerId` | string | 스팀 ID (고유 식별자) |
| `LifetimeSeconds` | int | 마지막 생존 시간(초) |
| `TagType` | string | 독택 타입 (예: `SMPZ_Dogtag_DeathWish_1` ~ `5`, 일반 독택 등) |
| `BloodType` | string | 혈액형 (O+, O-, A+, A-, B+, B-, AB+, AB-, None) |
| `PlayerKillCount` | int | 플레이어 킬 수 |
| `AIKillCount` | int | AI 킬 수 |
| `LastUpdateTime` | string | 마지막 업데이트 시각 |

---

## 참고 사항

- **자동 생성:** 서버가 플레이어 사망/독택 생성 시 자동으로 갱신합니다.
- **최대 1000명:** 저장되는 플레이어 수는 최대 1000명이며, 생존 시간이 짧은 순으로 오래된 항목이 삭제됩니다.
- **수동 편집 비권장:** 잘못된 형식이나 데이터는 오동작을 유발할 수 있습니다.
- **Config vs Data:** `Config\` 폴더는 설정, `Data\` 폴더는 런타임 데이터입니다.

[독택 기본 설정 →](DogtagSettings)