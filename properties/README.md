# Карточки свойств

Карточка объясняет, когда выбирать форму свойства, как ограничить её смысл и
что должен зафиксировать потребитель. Машиночитаемые идентификаторы,
статусы, evidence refs и отношения находятся в [каталоге](../pattern-catalog.yml);
не дублируй их вручную в отдельном реестре.

## Профиль карточки

Каждая карточка содержит определение и формальную форму, область и
предусловия, сигналы выбора, противопоказания, последствия и ограничения,
стратегию генерации, семантику oracle, критерии качества, связанные паттерны,
что записать в спецификации и evidence. Формулы — схемы, а не требования к
конкретной системе.

| ID | Паттерн | Карточка |
|---|---|---|
| `pbt-patterns.properties.invariant` | Инвариант | [invariant.md](invariant.md) |
| `pbt-patterns.properties.idempotence` | Идемпотентность | [idempotence.md](idempotence.md) |
| `pbt-patterns.properties.round-trip` | Round-trip | [round-trip.md](round-trip.md) |
| `pbt-patterns.properties.monotonicity` | Монотонность | [monotonicity.md](monotonicity.md) |
| `pbt-patterns.properties.equivalence` | Эквивалентность | [equivalence.md](equivalence.md) |
| `pbt-patterns.properties.state-transition` | Переход состояния | [state-transition.md](state-transition.md) |

Примеры в карточках имеют статус `illustrative`: это условные учебные схемы,
созданные для объяснения формы. Они не описывают систему-потребителя и не
являются готовыми требованиями.
