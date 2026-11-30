# Συνεισφορά — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · **Ελληνικά** · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Έκδοση: 0.2.1 · Τελευταία ενημέρωση: 2026-11-20

1. Κάντε fork αυτό το αποθετήριο.
2. Αντιγράψτε το `data/packs/example.json` στο `data/packs/<your-pack-id>.json` (το όνομα του αρχείου είναι το id του πακέτου) και συμπληρώστε το, ή μετατρέψτε ένα υπολογιστικό φύλλο σε πακέτο με `node scripts/import_csv.mjs` (βλ. `docs/contributor-guide.md`).
3. Εκτελέστε `python3 scripts/validate.py` και `npm test`, έπειτα `node scripts/build.mjs` ώστε το πακέτο να βρίσκεται στο `index.html`.
4. Ανοίξτε ένα pull request — οι συνεισφορές δεδομένων δεν απαιτούν προγραμματισμό.
5. Δεν χρειάζεται προγραμματισμός: δοκιμάστε πρώτα το πακέτο στη σελίδα (καρτέλα «Packs», κουμπί «Import»), και έπειτα στείλτε το αρχείο σε ένα issue ή pull request· ένας συντηρητής το προσθέτει στο `data/packs/`.

## Κανόνες

- Ένα πακέτο = ένα αρχείο, με όνομα το id του πακέτου.
- Να παραθέτετε πάντα πηγή.
- Συνεισφέρετε μόνο υλικό που μπορείτε νόμιμα να μοιραστείτε (χωρίς αντιγραμμένο κείμενο υπό πνευματικά δικαιώματα).
- Να είστε ευγενικοί: βλ. Κώδικα Δεοντολογίας.

## Προσθήκη πακέτου ερωτήσεων

1. Επιλέξτε πρώτα την πηγή. Ένα πακέτο χώρας πρέπει να προέρχεται από τη δημόσια τράπεζα ερωτήσεων εκείνης της χώρας (ή από άλλη πηγή που μπορείτε νόμιμα να μοιραστείτε): σημειώστε την έκδοση, την ημερομηνία και τη διεύθυνση ιστού. Μην αντιγράφετε από βιβλίο, μάθημα ή ιστότοπο εκτός αν το επιτρέπει η άδειά του· αν δεν μπορείτε να αντιγράψετε, γράψτε πρωτότυπες ερωτήσεις και πείτε το στο `source`.
2. Αντιγράψτε το `data/packs/example.json` στο `data/packs/<your-pack-id>.json`. Το όνομα του αρχείου είναι το id του πακέτου: πεζά γράμματα, ψηφία και παύλες, για παράδειγμα `hu-ham-a`. Συμπληρώστε την κεφαλίδα: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, και τους κανόνες `exam` μόνο όταν οι επίσημοι κανόνες είναι δημοσιευμένοι (με την πηγή τους).
3. Προσθέστε τις ερωτήσεις: με το χέρι στο αρχείο, ή από υπολογιστικό φύλλο αποθηκευμένο ως CSV με `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (στήλες και επιλογές: `docs/contributor-guide.md`). Κρατήστε την επίσημη αρίθμηση στα `id` και `source`.
4. Ελέγξτε το πακέτο απέναντι στην επίσημη τράπεζα (`docs/verify-against-official-bank.md`): κάθε κείμενο ερώτησης, κάθε απάντηση και κάθε σωστή απάντηση· ζητήστε από δεύτερο άτομο να ελέγξει ένα δείγμα, και γράψτε στο pull request ποιος έλεγξε τι και πώς.
5. Εκτελέστε `python3 scripts/validate.py`, έπειτα `node scripts/build.mjs` (βάζει το πακέτο στο `index.html`) και `npm test`. Μπορείτε επίσης να δοκιμάσετε το πακέτο πριν το στείλετε: ανοίξτε το `index.html`, καρτέλα «Packs», κουμπί «Import».
6. Ανοίξτε ένα pull request ή issue και πείτε ποια έκδοση χρησιμοποιήσατε και με ποιους όρους μπορείτε να τη μοιραστείτε. Ένα πακέτο χωρίς δηλωμένη πηγή δεν συγχωνεύεται.
