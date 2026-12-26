# Ashen Realms

Процедурный 2.5D dungeon-roguelite для [Omarchy Game Vibes](https://omarchy.org) и браузеров (Windows / Linux / macOS), написанный в одном HTML-файле на Three.js с процедурными текстурами, Web Audio синтезом и поддержкой тем оформления.

## Как поиграть

### 1. В браузере (Windows / Linux / macOS, без скачивания)
Открой игру прямо по ссылке:
**https://patyaikasha.github.io/omarchy-ashen-realms-game/**

### 2. Офлайн на Windows (портативный архив)
1. Скачай `ashen-realms-windows.zip` из последнего релиза:
   **https://github.com/PatyaiKasha/omarchy-ashen-realms-game/releases/latest**
2. Распакуй архив и запусти `Play-Ashen-Realms.bat` (или открой `ashen-realms\index.html` в Chrome, Edge или Firefox).

### 3. В Omarchy Game Vibes (Linux)
```bash
omarchy games vibes install https://github.com/PatyaiKasha/omarchy-ashen-realms-game
```
Или через меню Omarchy: **Install → Gaming → Game Vibes**.

## Концепция и основные системы

- **Процедурная генерация подземелий** — каждый этаж (Realm) генерирует связную карту комнат (входной зал, боевые комнаты с колоннами и ловушками, сокровищницы, древние святилища и зал босса) с миникартой в HUD.
- **Боевая система и управление** — отзывчивое движение, направленный удар **Ember Slash** (каждый 3-й удар комбо выпускает пробивающую **Ember Wave**), рывок **Ash Dash** с окном неуязвимости, хит-флеши, отбрасывание, тряска камеры и частицы.
- **Враги и ИИ** — **Ash Stalker** (рывок ближнего боя), **Cinder Cultist** (телеграфируемый выстрел лучом/сферой), **Brimstone Brute** (тяжёлый удар по области).
- **Боссы этажей** — **The Ashen Warden**, **Cinder Sovereign**, **Hollow Pyromancer** и **Eternal Ash Lord** с фазами и телеграфируемыми атаками (круговой залп, рывок по линии, метеоритный дождь).
- **Ловушки, сокровища и события** — шипастые плиты (наносят урон и игроку, и врагам), разбиваемые урны, сундуки с реликвиями и **Ancient Ash Shrines** с выбором риск/награда.
- **Реликвии и прокачка в забеге** — 8 стакаемых реликвий (*Chain Spark*, *Vampiric Fang*, *Frost Edge*, *Twin Ember*, *Iron Ward*, *Swift Gale*, *Crit Sigil*, *Blazing Trail*), сбор душ для повышения уровня.
- **Постоянная мета-прогрессия и древо навыков** — **Ash Shards** сохраняются после смерти и тратятся в постоянном **Ashen Skill Tree** (*Ashen Heart*, *Keen Edge*, *Cinder Stride*, *Alchemist Satchel*, *Ash Harvester*, *Phoenix Ember*).
- **Система сохранений** — прогресс текущего забега автоматически сохраняется при зачистке и смене комнат, а мета-прогресс и лучший счёт хранятся постоянно.

## Управление

| Клавиши | Действие |
| --- | --- |
| `W A S D` / `Стрелки` | Передвижение |
| `Space` / `ЛКМ` | Ember Slash (3-й удар выпускает Ember Wave) |
| `Shift` / `ПКМ` / `K` | Ash Dash (рывок с неуязвимостью) |
| `E` | Открыть сундук / активировать святилище / спуститься в портал |
| `F` | Выпить Healing Flask |
| `1` `2` `3` | Выбор реликвии или дара святилища |
| `T` | Открыть постоянное древо навыков (Ashen Skill Tree) |
| `Esc` / `P` | Пауза (`Q` на паузе — выход в Game Vibes) |
| `M` | Включить / выключить звук |
| `?` | Справка по управлению |
