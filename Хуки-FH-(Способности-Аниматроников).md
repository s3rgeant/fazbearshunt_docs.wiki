# [ФРЕДДИ]()
## hook.Run(`"FH_BlindRageStart"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается когда Фредди начал поиск цели с помощью Слепой Ярости

## hook.Run(`"FH_BlindRageFailed"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается когда Слепая Ярость Фредди не смогла получить цель

## hook.Run(`"FH_BlindRageSuccess"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается после успешного получения цели для Слепой Ярости Фредди

# [БОННИ]()
## hook.Run(`"FH_YoursMineStart"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после начала способности Бонни "Чужим Взглядом"

## hook.Run(`"FH_YoursMineSpectating"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после того как Бонни начинает следить за кем-то с помощью "Чужим Взглядом"

## hook.Run(`"FH_YoursMineEnd"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после того как Бонни закончил следить за кем-то с помощью "Чужим Взглядом"

# [ЧИКА]()
## hook.Run(`"FH_MinePlanted"`, `ply` = _Player_, `ent` = _Entity_, `cupcake` = _Entity_)

Вызывается после того как Чика успешно заспавнила кекс

# [ШЕДОУ ФРЕДДИ]()
## hook.Run(`"FH_SFreddySubmergeOut"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди выходит из невидимости

## hook.Run(`"FH_SFreddySubmergeIn"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди начал входить в невидимость

## hook.Run(`"FH_SFreddySubmergePostIn"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди полностью вошёл в невидимость

# [ЗОЛОТОЙ ФРЕДДИ]()
## hook.Run(`"FH_OutworldStart"`, `wgfreddy` = _Player_, `victim` = _Player_)

Вызывается после того как Золотой Фредди выбрал цель.

## hook.Run(`"FH_OutworldEnd"`, `wgfreddy` = _Player_, `victim` = _Player_)

Вызывается после того как Загранное Измерение отключается для Золотого Фредди и цели.

Всегда проверяйте здесь игроков на валидность, ведь Загранное Измерение может отключиться из-за того, что один игрок выходит с сервера.