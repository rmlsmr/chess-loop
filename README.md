# Шахматные дебюты

Откройте [тренажёр](https://rmlsmr.github.io/chess-loop/) или локальный файл `index.html`. В ферзевом гамбите вы играете белыми, в староиндийской защите — чёрными. В каждой группе десять линий. Выберите фигуру и поле двумя нажатиями или перетащите фигуру на подсвеченное поле. За пределами доски ход отменяется. Каждая линия открывается с готовой позиции перед первым различающимся ходом вашей стороны. За белых вы начинаете с 4-го хода, за чёрных — с 6-го. После последнего хода «Заново» открывает стартовую позицию этой линии, а «Следующий» переключает на следующую линию в группе. После последнего варианта группа начинается с первого.

## Telegram Mini App

В [@BotFather](https://t.me/BotFather) создайте отдельного бота командой `/newbot`. Затем через `/setmenubutton` выберите этого бота, укажите URL `https://rmlsmr.github.io/chess-loop/` и название кнопки «Играть». Для открытия тренажёра через кнопку меню достаточно этой настройки.

## Староиндийская защита

Первые десять ходов обеих сторон из партий базы мастеров Lichess.

- [Классика · Мар-дель-Плата](https://explorer.lichess.ovh/masters/pgn/Bb84DDPp)
- [Разменный вариант](https://explorer.lichess.ovh/masters/pgn/Z9m8WIvY)
- [Система Петросяна · раннее d5](https://explorer.lichess.ovh/masters/pgn/vCWbaKm4)
- [Земиш · подрыв …c5](https://explorer.lichess.ovh/masters/pgn/OJwnKmKw)
- [Атака четырёх пешек](https://explorer.lichess.ovh/masters/pgn/f8kl3qGz)
- [Система Авербаха](https://explorer.lichess.ovh/masters/pgn/x1NfADEP)
- [Макогонов · пешка h3](https://explorer.lichess.ovh/masters/pgn/ln48UCHz)
- [Раннее Bg5 · план с Qd2](https://explorer.lichess.ovh/masters/pgn/HGsI2RrJ)
- [Слон на d3 · вторжение на d4](https://explorer.lichess.ovh/masters/pgn/jfAHgH1x)
- [Конь на g3 · борьба за h5](https://explorer.lichess.ovh/masters/pgn/crY4ZXZU)

## Звуки

Готовые эффекты Kenney, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), встроены в HTML в формате WAV.

- [Impact Sounds](https://github.com/Boyquotes/kenney-impact-sounds-for-godot/tree/999dd1684873f8b020a3aa5b26e713da21688924) — impact_wood_light_001.ogg.
- [Interface Sounds](https://github.com/Calinou/kenney-interface-sounds/tree/4596a49eaf5a533948d49a47467f606bcdea70ff) — error_004.wav, два воспроизведения.

## Источники ферзевого гамбита и архивных линий


Названия и варианты сверены с [Lichess Chess Openings](https://github.com/lichess-org/chess-openings) (CC0). Четыре последовательности ходов взяты из партий базы Lichess Masters — [Лондонская система](https://explorer.lichess.ovh/masters/pgn/cJsGI6A4), [вариант Алапина](https://explorer.lichess.ovh/masters/pgn/cIEwGCDd), [французская защита](https://explorer.lichess.ovh/masters/pgn/e09n1mAb) и [защита Каро-Канн](https://explorer.lichess.ovh/masters/pgn/YVtNDDGm).

Ходы проверены с помощью [python-chess](https://github.com/niklasf/python-chess). SVG-фигуры нарисованы для этого тренажёра.

## Дебютные ловушки

Ещё десять учебных линий показывают конкретную ошибку чёрных. При другой защите комбинация может не сработать. Каждая линия заканчивается на мате или материальном выигрыше. Первые десять дебютов сохранены без изменений.

1. [Дебют Гроба, Wall — Puke, 1996, Bill Wall, 700 Opening Traps](https://www.indianchess.org/assets/docs/700_Opening_Traps.8494311.pdf#page=25)
2. [Мат Легаля](https://chess.phd/learn/checkmates/legals-mate/)
3. [Спёртый мат в защите Каро-Канн](https://chessatlas.app/en/traps/caro-kann-smothered-mate/)
4. [Гамбит Теннисона](https://www.chess.com/blog/iiAscari/the-tennison-gambit-icbm-by-ascari)
5. [Вскрытый шах в русской партии](https://ankichess.com/openings/against/petrov-defense)
6. [Принятый ферзевый гамбит](https://ankichess.com/openings/after/d4-d5)
7. [Атака Хоптона](https://chessdelta.com/chess-openings/dutch-defense/)
8. [Детский мат, учебные материалы ФИДЕ](https://fide.com/docs/presentations/Curriculum%20Chess%20for%20Refugees.pdf#page=104)
9. [Защита Дамиано, C40](https://github.com/lichess-org/chess-openings/blob/master/c.tsv)
10. [Ловушка Халосара](https://ankichess.com/openings/after/d4-d5)

## Лондонская система

Десять дополнительных линий за белых. Названия описывают расстановку или план чёрных. В каждой линии сохранён порядок первых 19 полуходов партии из Lichess Masters.

1. [Классика · размен на g3](https://explorer.lichess.ovh/masters/pgn/k0as4oSb)
2. [Симметрия · раннее …Bf5](https://explorer.lichess.ovh/masters/pgn/751DRMPG)
3. [Ферзь на b6 · давление на b2](https://explorer.lichess.ovh/masters/pgn/IaDOoeoc)
4. [Староиндийская · прорыв …e5](https://explorer.lichess.ovh/masters/pgn/Cm03rlgU)
5. [Новоиндийская · слон на b7](https://explorer.lichess.ovh/masters/pgn/lIbVVUCI)
6. [Голландская · пешка на f5](https://explorer.lichess.ovh/masters/pgn/wvL8wje4)
7. [Связка · слон на g4](https://explorer.lichess.ovh/masters/pgn/0HUsil6e)
8. [Раннее …Nc6 · взятие на c4](https://explorer.lichess.ovh/masters/pgn/c1ZM9jqe)
9. [Джобава · схема с …g6 и …d5](https://explorer.lichess.ovh/masters/pgn/QeKUrKK5)
10. [Погоня за слоном · раннее …Nh5](https://explorer.lichess.ovh/masters/pgn/wIOIsDJS)

## Ферзевый гамбит

В десяти партиях из Lichess Masters белые начинают с d4, c4 и Nf3. Все партии начинаются с 1.d4 d5 2.c4. Ссылки ведут на полные записи в формате PGN.

1. [Принятый · наступление …b5 и …c4](https://explorer.lichess.ovh/masters/pgn/7nSkHboY)
2. [Принятый · изолированная пешка d4](https://explorer.lichess.ovh/masters/pgn/CHC6dowG)
3. [Принятый · связка …Bg4](https://explorer.lichess.ovh/masters/pgn/Ls3xqKhb)
4. [Отказанный · защита Ласкера](https://explorer.lichess.ovh/masters/pgn/WP0eDt67)
5. [Защита Тарраша · прорыв …d4](https://explorer.lichess.ovh/masters/pgn/kMrxHva3)
6. [Защита Чигорина · раннее …Nc6](https://explorer.lichess.ovh/masters/pgn/vpyi4sR4)
7. [Славянская · взятие на c4](https://explorer.lichess.ovh/masters/pgn/wDDEy97W)
8. [Славянская · разменный вариант](https://explorer.lichess.ovh/masters/pgn/WSQurYWz)
9. [Славянская · раннее …a6](https://explorer.lichess.ovh/masters/pgn/UbpLQJEX)
10. [Полуславянская · меранский вариант](https://explorer.lichess.ovh/masters/pgn/72Yr5Ggz)
