# hook.Run(`"FH_BlindRageStart"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается когда Фредди начал поиск цели с помощью Слепой Ярости

# hook.Run(`"FH_BlindRageFailed"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается когда Слепая Ярость Фредди не смогла получить цель

# hook.Run(`"FH_BlindRageSuccess"`, `ply` = _Player_, `ent` = _Entity_, `victim` = _Player_)

Вызывается после успешного получения цели для Слепой Ярости Фредди

# hook.Run(`"FH_YoursMineStart"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после начала способности Бонни "Чужим Взглядом"

# hook.Run(`"FH_YoursMineSpectating"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после того как Бонни начинает следить за кем-то с помощью "Чужим Взглядом"

# hook.Run(`"FH_YoursMineEnd"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается после того как Бонни закончил следить за кем-то с помощью "Чужим Взглядом"

# hook.Run(`"FH_MinePlanted"`, `ply` = _Player_, `ent` = _Entity_, `cupcake` = _Entity_)

Вызывается после того как Чика успешно заспавнила кекс

# hook.Run(`"FH_SFreddySubmergeOut"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди выходит из невидимости

# hook.Run(`"FH_SFreddySubmergeIn"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди начал входить в невидимость

# hook.Run(`"FH_SFreddySubmergePostIn"`, `ply` = _Player_, `ent` = _Entity_)

Вызывается после того как Шедоу Фредди полностью вошёл в невидимость

# hook.Run(`"FH_OutworldStart"`, `wgfreddy` = _Player_, `victim` = _Player_)

Вызывается после того как Золотой Фредди выбрал цель.

# hook.Run(`"FH_OutworldEnd"`, `wgfreddy` = _Player_, `victim` = _Player_)

Вызывается после того как Загранное Измерение отключается для Золотого Фредди и цели.

Всегда проверяйте здесь игроков на валидность, ведь Загранное Измерение может отключиться из-за того, что один игрок выходит с сервера.

# hook.Run(`"FH_PlayerShouldJumpscare"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается перед скримером игрока. Вернув здесь false, можно запретить игроку `ply` скримерить игрока `target`.

# hook.Run(`"FH_AnimatronicJumpscare"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_, `data` = _table_)

`data` имеет такую структуру:
{
delay = _int_,
char = _string_,
dist = _float_,
wep = _string_
}

delay это время, через которое умрёт `target`. char это имя аниматроника, например, `sfreddy`. dist это расстояние между игроком и аниматроником во время скримера. wep это класс оружия (рук аниматроников от первого лица) которые имеют аниматроники.

# hook.Run(`"FH_JumpscareEvent"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Entity_, `dist` = _float_)

Вызывается перед заморозкой игроков в скримере.

# hook.Run(`"FH_OverrideVoiceline"`, `ply` = _Player_, `anim` = _string_, `line` = string)

Вызывается перед включением реплик у аниматроников, позволяет заменить уже проигрывающийся `line` тем, что вы вернёте.