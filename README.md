![DMDAN, твій майстер підземель](assets/banner.png)

# dnd-dm-simple

Скіл для Claude, який веде настільну рольову гру в ролі Майстра Гри. Сумісний з D&D 5e, за бажанням гравця підлаштовується під інші системи. Неофіційний фанатський проєкт, не пов'язаний із Wizards of the Coast.

Правила виросли з двох років гри та тестування: кожне з них виправляє щось, що реально ламалося за столом.

## Що вміє

- Кидки через Python з показом формули
- Чітка ініціатива: ходи NPC відіграються повністю, гравця питають лише на його ході
- Рятункові кидки смерті та введення нового персонажа
- NPC знають тільки те, що могли дізнатися
- Кнопки вибору поза боєм і меню заклинань

## Встановлення

- **Claude Code (плагін):**
  ```
  /plugin marketplace add KotoMain/dnd-dm-simple-repo
  /plugin install dnd-dm-simple@kotomain-skills
  ```
- **Claude Code (вручну):** скопіюйте папку `skills/dnd-dm-simple` у `~/.claude/skills/`
- **Claude (застосунок чи сайт):** завантажте `dnd-dm-simple.zip` зі сторінки [Releases](../../releases) як власний скіл

Далі напишіть: «Зіграймо в D&D».

## Як зберігається стан

Ця версія не використовує окремий YAML-файл зі станом кампанії. Інвентар, HP, NPC, квести та локація ведуться в тексті й пам'яті поточної розмови; бій окремо супроводжується коротким підсумком стану. У довгих іграх варто час від часу просити Claude дати зведення.

## Обмеження

- Кидки генеруються пачкою наперед (економія токенів). ДМ бачить майбутні значення, тому це не «сліпі» кидки: чесність тримається на правилі брати їх по черзі.

## Відгуки

Грали? Напишіть в [Issues](../../issues), що сподобалось, а де ДМ накосячив. Баги, ідеї та історії про те, як гоблін з'їв вашого барда, вітаються.

## English

A Claude skill that runs tabletop RPG sessions as a Game Master (5e compatible, unofficial). Features Python dice rolls, strict initiative order and death saves. The skill instructions are written in Ukrainian.

The **simple** version does not use a separate YAML campaign-state file. Character state, inventory, NPCs, quests and location are maintained in the conversation and summarized by the Game Master when requested. Install in Claude Code with `/plugin marketplace add KotoMain/dnd-dm-simple-repo`, or copy the `skills/dnd-dm-simple` folder to `~/.claude/skills/`. For Claude Desktop/web, upload `dnd-dm-simple.zip` from the Releases page.

## Ліцензія

MIT
