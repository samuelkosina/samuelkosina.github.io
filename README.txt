PORTFOLIO – ČESKÁ A ANGLICKÁ VERZE

INSTALACE
Rozbalte archiv přímo do kořenové složky existujícího webu. Nahraďte
původní anglické HTML soubory opravenými kopiemi a přidejte složku CZ/.
Složku images/ a style.css ponechte v kořenové složce beze změny.
Česká úvodní stránka: CZ/czindex.html (nikoli výchozí adresa CZ/).

ČESKÉ SOUBORY
CZ/czindex.html
CZ/czinfo.html
CZ/czCOMM.html
CZ/czartificialentities.html
CZ/czDUCHODCE.html
CZ/czexp.html
CZ/czCHALK.html
CZ/czinfame.html
CZ/czNARROW.html
CZ/czPALIMPSEST.html
CZ/czPLANYRKAworkshop.html
CZ/czPROJECTPLANYRKA.html
CZ/czstagedesign.html
CZ/czTRANSFORMATIONSS.html

OPRAVY ANGLICKÝCH ORIGINÁLŮ (kopie v kořeni archivu)
Soubor                          Oprava
index.html                      CZ/index.html → CZ/czindex.html
info.html                       CZ/index.html → CZ/czinfo.html
COMM.html                       ../style.css → style.css; CZ/COMM.html → CZ/czCOMM.html
artificialentities.html         ../style.css → style.css; CZ/artificialentities.html → CZ/czartificialentities.html
DUCHODCE.html                   ../style.css → style.css; CZ/DUCHODCE.html → CZ/czDUCHODCE.html
exp.html                        ../style.css → style.css; CZ/exp.html → CZ/czexp.html; odstraněna koncová mezera v cestě k exp_scan.JPG
CHALK.html                      ../style.css → style.css; CZ/CHALK.html → CZ/czCHALK.html
infame.html                     ../style.css → style.css; CZ/infame.html → CZ/czinfame.html
NARROW.html                     ../style.css → style.css; CZ/NARROW.html → CZ/czNARROW.html
PALIMPSEST.html                 ../style.css → style.css; CZ/PALIMPSEST.html → CZ/czPALIMPSEST.html
PLANYRKAworkshop.html            ../style.css → style.css; CZ/PLANYRKAworkshop.html → CZ/czPLANYRKAworkshop.html
PROJECTPLANYRKA.html             ../style.css → style.css; CZ/PROJECTPLANYRKA.html → CZ/czPROJECTPLANYRKA.html
stagedesign.html                ../style.css → style.css; CZ/stagedesign.html → CZ/czstagedesign.html
TRANSFORMATIONSS.html           ../style.css → style.css; CZ/TRANSFORMATIONSS.html → CZ/czTRANSFORMATIONSS.html

V ČEŠTINĚ
Všechny stránky mají lang="cs", český text, titulky a alt texty.
Sdílený CSS a média jsou odkazovány přes ../style.css a ../images/.
Odkazy na projekty v češtině zůstávají uvnitř CZ/, přepínač EN vede na přesný originál.

DALŠÍ OPRAVY
- CHALK, DUCHODCE, NARROW, PALIMPSEST, PLANYRKAworkshop, PROJECTPLANYRKA,
  artificialentities a infame: odstraněny duplicitní a přebytečné uzavírací tagy.
- PLANYRKAworkshop, PROJECTPLANYRKA, artificialentities, exp: explicitně uzavřeny odstavce.
- info: odstraněny osamocené uzavírací tagy </a> a </strong>.
- artificialentities: pracovní poznámka za </html> přesunuta do neviditelného HTML komentáře.
- V obou jazycích doplněn alternativní text zobrazení zvětšeného obrázku.
- Původní CSS třídy, struktura sloupců, pořadí médií a JS lightboxů zachovány.
- Původní rozdílné názvy (např. na hlavní stránce Hanoi House / v detailu Home Office)
  přeloženy samostatně jako Hanojský dům / Bydlení a práce; data a číslování ponechány.
- Názvy vlastních projektů, značek, osob, školních programů a nástrojů jsou ponechány tam,
  kde fungují jako vlastní názvy či oficiální označení.

VALIDACE
Všech 28 HTML souborů má vyvážené tagy a každý interní odkaz na HTML stránku
vede na existující soubor se správnou velikostí písmen. JS bloky jsou shodné
s originály a prošly syntaktickou kontrolou. CSS třídy i pořadí médií jsou shodné.

OMEZENÍ
style.css ani složka images/ nebyly přiloženy; proto nelze ověřit skutečnou
dostupnost souborů, vizuální výsledek nebo přehrávání videí v prohlížeči.
Původní .MOV odkazované přes <img> v PLANYRKAworkshop.html a .heic obrázek
v artificialentities.html mohou být v některých prohlížečích nefunkční.
Tyto prvky a logika lightboxu nebyly měněny v souladu se zadáním.
