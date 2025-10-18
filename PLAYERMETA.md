# [SERVER & CLIENT]
Следующие функции можно использовать на игроке как на сервере, и на клиенте.
## РОЛЬ ИГРОКА
### [PLAYER](https://wiki.facepunch.com/gmod/Player):IsSurvivor()
- Выживший ли игрок?
### [PLAYER](https://wiki.facepunch.com/gmod/Player):IsAnimatronic()
- Аниматроник ли игрок?

# [SERVER]
Следующие функции можно использовать на игроке только на сервере.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):ReturnToSpawn()
- В отличии от [ENTITY:Spawn()](https://wiki.facepunch.com/gmod/Entity:Spawn), просто меняет позицию игрока на спавн, без изменений самого игрока.

### [PLAYER](https://wiki.facepunch.com/gmod/Player):SuppressRagdollSpawn(`bool`)
- Позволяет отменить спавн посмертного регдолла игроку. После попытки спавна регдолла, автоматически возвращается к значению `false`.

## ЗАСТРЕВАНИЯ
### [PLAYER](https://wiki.facepunch.com/gmod/Player):IsStuck()
- Проверяет, застрял ли игрок. В отличии от [ENTITY:IsInWorld()](https://wiki.facepunch.com/gmod/Entity:IsInWorld), проверяет хитбокс игрока.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):Unstuck()
- Пробует телепортировать игрока в место, где он не будет находиться внутри пропа или другого игрока. Используйте вместе с [PLAYER:IsStuck()](https://github.com/s3rgeant/fazbearshunt_docs/wiki/PLAYERMETA/_edit#playerisstuck)

## ТОЛКАНИЯ
### [PLAYER](https://wiki.facepunch.com/gmod/Player):SetPushImmune(`bool`)
- Выдача игроку иммунитета к отталкиваниям другими игроками.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):IsPushImmune()
- Имеет ли игрок иммунитет к отталкиваниям?
### [PLAYER](https://wiki.facepunch.com/gmod/Player):SetPushBlocked(`bool`)
- Может ли игрок толкать других игроков?
### [PLAYER](https://wiki.facepunch.com/gmod/Player):IsPushBlocked()
- Запрещено ли игроку толкать других игроков?

## ГОЛОСОВОЙ ЧАТ
### [PLAYER](https://wiki.facepunch.com/gmod/Player):SetAudible(`bool`)
- Установка слышимости игрока другими игроками.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):GetAudible()
- Слышит ли игрока другие игроки?
### [PLAYER](https://wiki.facepunch.com/gmod/Player):ForceListenPlayer(`Player`)
- Установить игроку насильное прослушивание другого игрока, при этом отключив слышимость других игроков.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):ResetListenPlayer()
- Убрать насильное прослушивание другого игрока.

## ЗОЛОТОЙ ФРЕДДИ
### [PLAYER](https://wiki.facepunch.com/gmod/Player):SetGFreddyImmune(`bool`)
- Установка иммунитета к способности Золотого Фредди
### [PLAYER](https://wiki.facepunch.com/gmod/Player):GetGFreddyImmune()
- Имеет ли игрок иммунитет к способности Золотого Фредди?

## ПОДАРКИ
Следующие функции уже используются режимом по умолчанию, и не позволяют игре выдать второй подарок игроку, если не подобран предыдущий.
### [PLAYER](https://wiki.facepunch.com/gmod/Player):SetGiftOwnership(`bool`)
- Установка, имеет ли игрок подарок?
### [PLAYER](https://wiki.facepunch.com/gmod/Player):GetGiftOwnership()
- Имеет ли игрок подарок?