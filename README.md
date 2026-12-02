# saltic-ai-way

Пути, которыми ИИ может писать на Saltic.

## systemone

Модель решений (System One: только выбор и «правда/ложь», без текста — tev1, Jev,
JevK5…) пишет программу из примитивов языка. В каждом месте ей предлагается
только допустимое, поэтому синтаксических ошибок не бывает; IDE собирает и
запускает код после каждого шага, и модель сама видит вывод и решает, готово ли.
Сверка с ожидаемым — только в итоге.

```
SALTIC_HOME=~/dev/rnd/saltic ~/dev/rnd/saltic/bootstrap/saltic systemone/main.saltic .cache/systemone 16777216 x86_64
SALTIC_HOME=~/dev/rnd/saltic .cache/systemone tev1:0.8b
```

Нужна Ollama на localhost:11434 с моделью. Протоколы — `systemone/results/<модель>.txt`.

| модель | 1. 2+3 | 2. (10−4)·3 | 3. текст | дата |
|---|---|---|---|---|
| tev1:0.8b | ✓ | ✗ взяла 10−3, вывела дважды | ✓ | 01.12.2026 |
| tev1:0.8b + геймпад (кнопка «убрать») | ✓ | ✗ то же: «убрать» видит, не жмёт | ✓ | 01.12.2026 |

## gamepad

MCP-сервер протокола «геймпад» (`saltic/docs/protocols/GAMEPAD.md`): модель водит
программу Saltic только двумя инструментами — `gamepad_pad` (какие кнопки сейчас есть,
до 8 за раз, страницы next/previous) и `gamepad_press` (нажать по id). Транспорт — почтовый
ящик программы `~/.cache/salticide/pad/` (пока у языка нет слушающего сокета). Первая
программа с ящиком — SalticIDE.

```
SALTIC_HOME=~/dev/rnd/saltic ~/dev/rnd/saltic/bootstrap/saltic gamepad/main.saltic .cache/gamepad 67108864 x86_64
install -Dm755 .cache/gamepad ~/.local/bin/saltic-gamepad
claude mcp add saltic-gamepad -- ~/.local/bin/saltic-gamepad
```

### exam — экзаменатор протокола

Водит открытую программу через MCP-сервер `saltic-gamepad` и проверяет требования
`GAMEPAD.md` (G-3…G-6, G-17, G-25…G-29): объявленный сосед = куда реально попал шаг,
роли и состояния из списков, кириллица без `\u`, неизвестная кнопка — ответ с причиной.

```
SALTIC_HOME=~/dev/rnd/saltic ~/dev/rnd/saltic/bootstrap/saltic gamepad/exam/main.saltic .cache/exam 67108864 x86_64
.cache/exam
```
