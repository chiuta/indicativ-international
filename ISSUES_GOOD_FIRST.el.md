# Πρώτα εύκολα issues

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · **Ελληνικά** · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Προσθέστε ένα πακέτο για την Ουγγαρία από τη δημόσια τράπεζα ερωτήσεων (`scripts/import_csv.mjs`, επίσημη αρίθμηση στα `id` και `source`, `source_url`, οι κανόνες εξέτασης με την πηγή τους)
- [ ] Προσθέστε ένα πακέτο για την Ιταλία από τη δημόσια τράπεζα ερωτήσεων, με την ίδια φροντίδα (έκδοση, διεύθυνση πηγής, αρίθμηση, κανόνες εξέτασης)
- [ ] Προσθέστε ένα πακέτο για τη Γερμανία (κλάση E ή A) από τη δημόσια τράπεζα ερωτήσεων, με την ίδια φροντίδα
- [ ] Προσθέστε ένα πακέτο για τη δική σας χώρα από την επίσημη τράπεζα ερωτήσεών της, σε οποιαδήποτε γλώσσα, και πείτε μας τι ελέγξατε
- [ ] Γράψτε έναν μετατροπέα από τον επίσημο μορφότυπο αρχείου μιας χώρας (PDF, υπολογιστικό φύλλο ή XML) στις στήλες CSV του `scripts/import_csv.mjs`
- [ ] Προσθέστε την ύλη CEPT HAREC (Σύσταση T/R 61-02) ως `syllabus` ενός πακέτου και συνδέστε κάθε ερώτηση με `syllabus_ref`
- [ ] Ζητήστε από έναν ραδιοερασιτέχνη να ελέγξει τις 50 ενσωματωμένες ερωτήσεις εξάσκησης και να αναφέρει κάθε λανθασμένη απάντηση ή ασαφή διατύπωση
- [ ] Ξανασχεδιάστε τα σχήματα κυκλωμάτων και κεραιών ενός πακέτου ως περιορισμένο SVG, καθένα με εναλλακτικό κείμενο `figure_alt`
- [ ] Δοκιμάστε τον προσομοιωτή εξετάσεων με αναγνώστη οθόνης (NVDA, VoiceOver ή Orca) και αναφέρετε τι είναι δύσκολο στη χρήση
- [ ] Ζητήστε από φυσικό ομιλητή να ελέγξει τα κείμενα της διεπαφής της γλώσσας σας στο `src/i18n.mjs`

Δημιουργήστε τα όλα στο GitHub με το `scripts/create_issues.sh` (χρειάζεται το CLI `gh`).
