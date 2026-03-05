# 독택 기본 설정 (DogtagSettings)

**파일 경로:** `$profile:EnhancedDogtag\Config\DogtagSettings.json`

독택 시스템의 기본 동작(루팅, Death Wish, 표시 옵션 등)을 정의하는 설정 파일입니다. **독택 거래**와는 별도로, 독택 아이템 자체의 동작을 제어합니다.

---

## 최상위 설정

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `Version` | int | 10 | 설정 버전 (수정 권장하지 않음) |
| `DogtagEnabled` | bool | true | 독택 시스템 전체 활성화 (1=켜기, 0=끄기) |

---

## GeneralDogtagSettings (일반 독택 설정)

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `AllowDogtagLooting` | bool | true | 사망 시 독택 루팅 허용 |
| `DisableSuicideDogtagLooting` | bool | false | 자살 시 독택 루팅 비활성화 |
| `EnableDogtagRespawnDelay` | bool | false | 독택 리스폰 지연 사용 |
| `DogtagRespawnDelaySeconds` | int | 300 | 독택 리스폰 지연 시간(초) |
| `ShowPlayerKills` | bool | true | 플레이어 킬 수 표시 |
| `ShowAIKills` | bool | true | AI 킬 수 표시 |
| `DistanceUnit` | int | 0 | 거리 단위 (0=미터, 1=피트 등) |
| `ShowDistance` | bool | true | 거리 표시 |
| `KeepKillCountsOnDeath` | bool | true | 사망 시 킬 카운트 유지 |
| `UseCustomAINameDisplay` | bool | false | AI 커스텀 이름 표시 사용 |
| `CustomAINameList` | array | [] | AI 커스텀 이름 목록 |
| `CustomAIBossNameList` | array | [] | AI 보스 커스텀 이름 목록 |

---

## DeathWishSettings (Death Wish 설정)

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `DeathWishEnabled` | bool | true | Death Wish 기능 활성화 |
| `ShowLifetimeToDeathWish` | bool | true | Death Wish까지 생존 시간 표시 |
| `ShowPlayerKillsToDeathWish` | bool | true | Death Wish까지 플레이어 킬 수 표시 |
| `ShowAIKillsToDeathWish` | bool | true | Death Wish까지 AI 킬 수 표시 |
| `DeathWishConditionType` | int | 0 | Death Wish 조건 타입 (0=AND, 1=OR 등) |
| `KeepDeathWishOnDeath` | bool | true | 사망 시 Death Wish 레벨 유지 |
| `ShowSpecialPhrase` | int | 1 | 특수 문구 표시 모드 |
| `DeathWishRespawnEnabled` | bool | true | Death Wish 리스폰 기능 활성화 |

---

## NeedDeathWishTimeSettings (Death Wish 시간 조건)

모든 시간 값은 **초 단위**입니다. (예: 21600 = 6시간)

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `NeedDeathWishInitialTime` | int | 21600 | 초기 Death Wish 생존 시간 |
| `NeedDeathWishLevel1Time` | int | 36000 | 레벨 1 생존 시간 |
| `NeedDeathWishLevel2Time` | int | 54000 | 레벨 2 생존 시간 |
| `NeedDeathWishLevel3Time` | int | 72000 | 레벨 3 생존 시간 |
| `NeedDeathWishLevel4Time` | int | 86400 | 레벨 4 생존 시간 |
| `NeedDeathWishLevel5Time` | int | 129600 | 레벨 5 생존 시간 |

---

## NeedDeathWishPlayerKillsSettings (Death Wish 플레이어 킬 조건)

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `NeedDeathWishPlayerKills1` | int | 50 | 레벨 1 플레이어 킬 수 |
| `NeedDeathWishPlayerKills2` | int | 100 | 레벨 2 플레이어 킬 수 |
| `NeedDeathWishPlayerKills3` | int | 200 | 레벨 3 플레이어 킬 수 |
| `NeedDeathWishPlayerKills4` | int | 300 | 레벨 4 플레이어 킬 수 |
| `NeedDeathWishPlayerKills5` | int | 500 | 레벨 5 플레이어 킬 수 |

---

## NeedDeathWishAIKillsSettings (Death Wish AI 킬 조건)

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `NeedDeathWishAIKills1` | int | 50 | 레벨 1 AI 킬 수 |
| `NeedDeathWishAIKills2` | int | 100 | 레벨 2 AI 킬 수 |
| `NeedDeathWishAIKills3` | int | 200 | 레벨 3 AI 킬 수 |
| `NeedDeathWishAIKills4` | int | 300 | 레벨 4 AI 킬 수 |
| `NeedDeathWishAIKills5` | int | 500 | 레벨 5 AI 킬 수 |

---

## DeathWishRespawnSettings (Death Wish 리스폰 확률)

각 Death Wish 레벨별 리스폰 시 적용될 확률(%)입니다.

| 항목 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `DeathWishRespawnChance1` | int | 10 | 레벨 1 리스폰 확률 (%) |
| `DeathWishRespawnChance2` | int | 30 | 레벨 2 리스폰 확률 (%) |
| `DeathWishRespawnChance3` | int | 50 | 레벨 3 리스폰 확률 (%) |
| `DeathWishRespawnChance4` | int | 75 | 레벨 4 리스폰 확률 (%) |
| `DeathWishRespawnChance5` | int | 100 | 레벨 5 리스폰 확률 (%) |

---

## 설정 예시

```json
{
  "Version": 10,
  "DogtagEnabled": true,
  "GeneralDogtagSettings": {
    "AllowDogtagLooting": true,
    "DisableSuicideDogtagLooting": false,
    "EnableDogtagRespawnDelay": false,
    "DogtagRespawnDelaySeconds": 300,
    "ShowPlayerKills": true,
    "ShowAIKills": true,
    "DistanceUnit": 0,
    "ShowDistance": true,
    "KeepKillCountsOnDeath": true,
    "UseCustomAINameDisplay": false,
    "CustomAINameList": [],
    "CustomAIBossNameList": []
  },
  "DeathWishSettings": {
    "DeathWishEnabled": true,
    "ShowLifetimeToDeathWish": true,
    "ShowPlayerKillsToDeathWish": true,
    "ShowAIKillsToDeathWish": true,
    "DeathWishConditionType": 0,
    "KeepDeathWishOnDeath": true,
    "ShowSpecialPhrase": 1,
    "DeathWishRespawnEnabled": true
  },
  "NeedDeathWishTimeSettings": {
    "NeedDeathWishInitialTime": 21600,
    "NeedDeathWishLevel1Time": 36000,
    "NeedDeathWishLevel2Time": 54000,
    "NeedDeathWishLevel3Time": 72000,
    "NeedDeathWishLevel4Time": 86400,
    "NeedDeathWishLevel5Time": 129600
  },
  "NeedDeathWishPlayerKillsSettings": {
    "NeedDeathWishPlayerKills1": 50,
    "NeedDeathWishPlayerKills2": 100,
    "NeedDeathWishPlayerKills3": 200,
    "NeedDeathWishPlayerKills4": 300,
    "NeedDeathWishPlayerKills5": 500
  },
  "NeedDeathWishAIKillsSettings": {
    "NeedDeathWishAIKills1": 50,
    "NeedDeathWishAIKills2": 100,
    "NeedDeathWishAIKills3": 200,
    "NeedDeathWishAIKills4": 300,
    "NeedDeathWishAIKills5": 500
  },
  "DeathWishRespawnSettings": {
    "DeathWishRespawnChance1": 10,
    "DeathWishRespawnChance2": 30,
    "DeathWishRespawnChance3": 50,
    "DeathWishRespawnChance4": 75,
    "DeathWishRespawnChance5": 100
  }
}
```

---

## DogtagTradeSettings와의 관계

| 파일 | 용도 |
|------|------|
| **DogtagSettings.json** | 독택 기본 동작 (루팅, Death Wish, 표시 등) |
| **DogtagTradeSettings.json** | 독택 거래 시스템 (아이템 교환, 조건 등) |

독택 거래를 사용하려면 `DogtagSettings.json`의 `DogtagEnabled`가 `true`여야 합니다.

[독택 거래 설정 →](DogtagTradeSettings)