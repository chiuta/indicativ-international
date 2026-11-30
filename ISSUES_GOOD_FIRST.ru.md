# Задачи для начинающих

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · **Русский** · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Добавить набор для Венгрии из публичного банка вопросов (`scripts/import_csv.mjs`, официальная нумерация в `id` и `source`, `source_url`, правила экзамена с их источником)
- [ ] Добавить набор для Италии из публичного банка вопросов с той же тщательностью (издание, адрес источника, нумерация, правила экзамена)
- [ ] Добавить набор для Германии (класс E или A) из публичного банка вопросов с той же тщательностью
- [ ] Добавить набор для вашей собственной страны из её официального банка вопросов на любом языке и сообщить нам, что вы проверили
- [ ] Написать конвертер из официального формата файлов одной страны (PDF, таблица или XML) в столбцы CSV для `scripts/import_csv.mjs`
- [ ] Добавить программу CEPT HAREC (Рекомендация T/R 61-02) как `syllabus` набора и связать каждый вопрос через `syllabus_ref`
- [ ] Попросить радиолюбителя проверить 50 встроенных тренировочных вопросов и сообщить о любом неверном ответе или неясной формулировке
- [ ] Перерисовать рисунки схем и антенн набора как ограниченный SVG, каждый с текстовой альтернативой `figure_alt`
- [ ] Проверить симулятор экзамена с программой экранного доступа (NVDA, VoiceOver или Orca) и сообщить, что неудобно в использовании
- [ ] Попросить носителя языка проверить тексты интерфейса вашего языка в `src/i18n.mjs`

Создайте их все на GitHub с помощью `scripts/create_issues.sh` (нужен `gh` CLI).
