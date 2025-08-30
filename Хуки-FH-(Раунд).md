# hook.Run(`"fh_prestartgame"`)

Вызывается перед выбором типа раунда. Вернув в этом хуке false, можно отменить выбор раунда.

Пример использования:

![ТЫКНИ](https://cdn.discordapp.com/attachments/1271431954792714282/1381198628659658773/image.png?ex=6846a4f6&is=68455376&hm=4a80d46db07eb3daa37cc6cbd482edaa3c7e00b0591d83a2b21c9e23470b2abb&)

Также посмотрите пример использования, где берётся код выдающий рандомному игроку Спрингтрапа, но вместо этого мы выдаём игроку Золотого Фредди [здесь.](https://github.com/s3rgeant/fazbearshunt_docs/blob/main/examples/gfreddy_custom_round.lua)

# hook.Run(`"fh_startgame"`, `roundType` = _int_)

Вызывается после выбора типа раунда, и выполнения изначальных функций раунда, такие как раздача ролей аниматроников, заморозка аниматроников и выдача шокера.

Верните в этом хуке false, чтобы отменить включение таймера, музыки и т.д.

# hook.Run(`"fh_poststartgame"`, `roundType` = _int_, animatronics = _table[Players]_)

Вызывается после разморозки аниматроников.

# hook.Run(`"fh_postendgame"`, `killerVictory` = _bool_, animatronics = _table[Players]_)

Вызывается после конца раунда, перед 10 секундным таймером отправки людей в лобби.