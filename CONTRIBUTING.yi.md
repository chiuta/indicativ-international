# בײַטראָגן — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · **ייִדיש** · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

ווערסיע: 0.2.1 · לעצטע אַקטואַליזירונג: 2026-11-20

1. פֿאָרקט דעם רעפּאָזיטאָריע.
2. קאָפּירט `data/packs/example.json` צו `data/packs/<your-pack-id>.json` (דער טעקע־נאָמען איז דער פּאַק־id) און פֿולט עס אויס, אָדער פֿאַרוואַנדלט אַ טאַבעלע אין אַ פּאַק מיט `node scripts/import_csv.mjs` (זעט `docs/contributor-guide.md`).
3. לאָזט לויפֿן `python3 scripts/validate.py` און `npm test`, דערנאָך `node scripts/build.mjs` כּדי דער פּאַק זאָל זײַן אין `index.html`.
4. עפֿנט אַ pull request — דאַטן־בײַטראָגן דאַרפֿן קיין פּראָגראַמירן נישט.
5. קיין פּראָגראַמירן איז נישט נייטיק: פּרוּווט דעם פּאַק צוערשט אויף דער זײַט (טאַב „פּאַקן“, קנעפּל „אימפּאָרט“), שיקט דערנאָך די טעקע אין אַן issue אָדער אַ pull request; אַן אָפּהאַלטער לייגט עס צו צו `data/packs/`.

## כּללים

- איין פּאַק = איין טעקע, געהייסן נאָך דעם פּאַק־id.
- ציטירט תּמיד אַ קוואַל.
- טראָגט בײַ נאָר מאַטעריאַל וואָס איר מעגט לעגאַל טיילן (קיין קאָפּירטער טעקסט אונטער קאָפּירעכט).
- זײַט גוט: זעט דעם פֿירונג־קאָדעקס.

## צוגעבן אַ פֿראַגע־פּאַק

1. קלײַבט צוערשט דעם מקור. אַ לאַנד־פּאַק מוז קומען פֿון יענעם לאַנדס עפֿנטלעכער פֿראַגע־באַנק (אָדער פֿון אַן אַנדערן מקור וואָס איר מעגט לעגאַל טיילן): שרײַבט אויף די אויסגאַבע, דאָס דאַטום און די וועב־אַדרעס. קאָפּירט נישט פֿון אַ בוך, אַ קורס אָדער אַ וועבזײַט סײַדן זייער ליצענץ דערלויבט עס; אויב איר קענט נישט קאָפּירן, שרײַבט אָריגינעלע פֿראַגעס און זאָגט דאָס אין `source`.
2. קאָפּירט `data/packs/example.json` צו `data/packs/<your-pack-id>.json`. דער טעקע־נאָמען איז דער פּאַק־id: קליינע אותיות, ציפֿערן און מינוסן, למשל `hu-ham-a`. פֿולט אויס דעם קאָפּ: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, און די `exam`־כּללים נאָר ווען די אָפֿיציעלע כּללים זענען פּובליקירט (מיט זייער מקור).
3. לייגט צו די פֿראַגעס: מיט דער האַנט אין דער טעקע, אָדער פֿון אַ טאַבעלע געראַטעוועט ווי CSV מיט `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (קאָלאָנען און אָפּציעס: `docs/contributor-guide.md`). האַלט די אָפֿיציעלע נומערירונג אין `id` און `source`.
4. פּריפֿט דעם פּאַק קעגן דער אָפֿיציעלער באַנק (`docs/verify-against-official-bank.md`): יעדן פֿראַגע־טעקסט, יעדן ענטפֿער און יעדן ריכטיקן ענטפֿער; לאָזט אַ צווייטן מענטש פּריפֿן אַ בײַשפּיל־אויסוואַל, און שרײַבט אין דעם pull request ווער האָט וואָס און ווי אַזוי געפּריפֿט.
5. לאָזט לויפֿן `python3 scripts/validate.py`, דערנאָך `node scripts/build.mjs` (עס לייגט דעם פּאַק אין `index.html`) און `npm test`. איר קענט אויך פּרוּוון דעם פּאַק איידער איר שיקט עס: עפֿנט `index.html`, טאַב „פּאַקן“, קנעפּל „אימפּאָרט“.
6. עפֿנט אַ pull request אָדער אַן issue און זאָגט וועלכע אויסגאַבע איר האָט גענוצט און אויף וועלכע תּנאָים איר מעגט עס טיילן. אַ פּאַק אָן אַ באַשטימטן מקור ווערט נישט צונויפֿגעפֿירט.
