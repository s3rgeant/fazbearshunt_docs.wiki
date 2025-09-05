## hook.Run(`"FH_PlayerShouldJumpscare"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_)

Вызывается перед скримером игрока. Вернув здесь false, можно запретить игроку `ply` скримерить игрока `target`.

## hook.Run(`"FH_HandleTaserHit"`, `ply` = _Player_)

Вызывается перед ударом Шокера по игроку. Вернув здесь false, действие Шокера отменится для `ply`

## hook.Run(`"FH_AnimatronicJumpscare"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Player_, `data` = _table_)

`data` имеет такую структуру:
{
delay = _int_,
char = _string_,
dist = _float_,
wep = _string_
}

delay это время, через которое умрёт `target`. char это имя аниматроника, например, `sfreddy`. dist это расстояние между игроком и аниматроником во время скримера. wep это класс оружия (рук аниматроников от первого лица) которые имеют аниматроники.

## hook.Run(`"FH_JumpscareEvent"`, `ply` = _Player_, `ent` = _Entity_, `target` = _Entity_, `dist` = _float_)

Вызывается перед заморозкой игроков в скримере.

## hook.Run(`"FH_OverrideVoiceline"`, `ply` = _Player_, `anim` = _string_, `line` = string)

Вызывается перед включением реплик у аниматроников, позволяет заменить уже проигрывающийся `line` тем, что вы вернёте.