# 매크로와 API

월드가 준비되면 `game.rutzSettlements`를 씁니다.

| 호출 | |
|---|---|
| `open(id)` | 창을 엽니다(id를 주면 그 정착지로). |
| `all()` | 모든 정착지. |
| `get(id)` | 정착지 하나, 없으면 `null`. |
| `current()` | 파티가 있는 곳, 없으면 `null`. |
| `setCurrent(id)` | GM: 파티가 있는 곳을 정합니다(`""`면 아무 데도). |
| `create({ name, level, focus })` | GM: 초점으로 새 정착지(`"commerce"`, `"religion"`, `"military"`, `"academic"`, `"port"`, `"frontier"`, `"arts"`, `"criminal"`). |
| `save(settlement)` | GM: 바꾼 정착지를 저장합니다. |
| `typeOf(s)`, `rankOf(s)` | 유형, 그곳의 최고 주문 랭크. |
| `typeFor(level)`, `spellRank(level)`, `taskLevel(level)` | 레벨별 규칙: 유형, 최고 주문 랭크, 수입 벌기 최고 과제. |
| `jobs(s)` | 수입 벌기 일거리: `[{ id, name, kind, level, note }]`. |
| `pay(level, mult)` | 과제 레벨의 DC와 수입(cp): `{ dc, failed, ranks, crit }`. |
| `trainings()` | 모든 훈련: `[{ id, actor, what, kind, days, done, trainer, feeCp, finished }]`. |
| `startTraining({ actor, what, kind, days, trainer, feeCp })` | 캐릭터 주인이 훈련을 시작합니다(수업료는 바로 냄). |
| `adjustTraining(id, days)` | GM: 날을 더하거나 뺍니다. |
| `reputation(s)`, `repTier(score)` | 점수(0–100)와 구간. |
| `changeReputation(id, delta, note)` | GM: 평판을 움직입니다. |
| `shops(id)`, `stockRules(id)`, `linkShop(actor, id)`, `createShops(s, picks)`, `rescaleShops(s)` | Rutz's PF2e Shop과 함께 쓰는 상점. |
| `edition` | 이 모듈에서는 `"lite"`. |

훅: `rutzSettlementsReady`(API), `rutzSettlementLevel`(정착지, 이전 레벨), `rutzSettlementReputation`(정착지, 이전 점수).

예 — 파티가 있는 곳의 평판 +5:
```js
const s = game.rutzSettlements.current();
if (s) await game.rutzSettlements.changeReputation(s.id, 5, "시장을 구함");
```
