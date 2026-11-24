# Macros & API

Once the world is ready, use `game.rutzSettlements`.

| Call | |
|---|---|
| `open(id)` | Opens the window (on that settlement, if given). |
| `all()` | Every settlement. |
| `get(id)` | One settlement, or `null`. |
| `current()` | Where the party is, or `null`. |
| `setCurrent(id)` | GM: marks where the party is (`""` for nowhere). |
| `create({ name, level, focus })` | GM: a new settlement from a focus (`"commerce"`, `"religion"`, `"military"`, `"academic"`, `"port"`, `"frontier"`, `"arts"`, `"criminal"`). |
| `save(settlement)` | GM: saves a changed settlement. |
| `typeOf(s)`, `rankOf(s)` | Its type, and the highest spell rank there. |
| `typeFor(level)`, `spellRank(level)`, `taskLevel(level)` | The rules by level: type, highest spell rank, highest Earn Income task. |
| `jobs(s)` | Its Earn Income jobs: `[{ id, name, kind, level, note }]`. |
| `pay(level, mult)` | A task level's DC and pay in copper: `{ dc, failed, ranks, crit }`. |
| `trainings()` | Every training: `[{ id, actor, what, kind, days, done, trainer, feeCp, finished }]`. |
| `startTraining({ actor, what, kind, days, trainer, feeCp })` | The character's owner starts a training (the fee is paid at once). |
| `adjustTraining(id, days)` | GM: days more or less. |
| `reputation(s)`, `repTier(score)` | The score (0–100) and its band. |
| `changeReputation(id, delta, note)` | GM: moves it. |
| `shops(id)`, `stockRules(id)`, `linkShop(actor, id)`, `createShops(s, picks)`, `rescaleShops(s)` | Shops with Rutz's PF2e Shop. |
| `edition` | `"lite"` in this module. |

Hooks: `rutzSettlementsReady` (the API), `rutzSettlementLevel` (settlement, old level), `rutzSettlementReputation` (settlement, old score).

Example — +5 reputation where the party is:
```js
const s = game.rutzSettlements.current();
if (s) await game.rutzSettlements.changeReputation(s.id, 5, "Saved the mayor");
```
