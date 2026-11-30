# Good first issues

**English** · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Add a pack for Hungary from the public question bank (`scripts/import_csv.mjs`, official numbering in `id` and `source`, `source_url`, the exam rules with their source)
- [ ] Add a pack for Italy from the public question bank, with the same care (edition, source address, numbering, exam rules)
- [ ] Add a pack for Germany (class E or A) from the public question bank, with the same care
- [ ] Add a pack for your own country from its official question bank, in any language, and tell us what you checked
- [ ] Write a converter from the official file format of one country (PDF, spreadsheet or XML) to the CSV columns of `scripts/import_csv.mjs`
- [ ] Add the CEPT HAREC syllabus (Recommendation T/R 61-02) as the `syllabus` of a pack and link each question with `syllabus_ref`
- [ ] Have a radio amateur review the 50 built-in practice questions and report any wrong answer or unclear wording
- [ ] Redraw the circuit and antenna figures of a pack as restricted SVG, each with a `figure_alt` text alternative
- [ ] Test the exam simulator with a screen reader (NVDA, VoiceOver or Orca) and report what is hard to use
- [ ] Have a native speaker review the interface texts of your language in `src/i18n.mjs`

Create them all on GitHub with `scripts/create_issues.sh` (needs the `gh` CLI).
