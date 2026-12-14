KREATIV PROBLEMLÖSNING I AKADEMI OCH SKOLA – v10
Overleaf- och GitHub-paket (triz-overleaf), 14 december 2026

KOPPLA TILL OVERLEAF VIA GITHUB
1. Välj New project > Import from GitHub i Overleaf och välj triz-overleaf
   (eller Menu > Sync > GitHub > Pull GitHub changes into Overleaf om projektet
   redan är kopplat).
2. Kontrollera att Compiler är inställd på XeLaTeX (styrs även av latexmkrc).
3. Kontrollera att Main document är main.tex och välj Recompile.

INNEHÅLL
main.tex       Bokens huvudfil (v10).
chapters/      Förord, 34 kapitel, fem appendix och 214 referenser (inkl. bildtexter och 4 TikZ-figurer).
images/        65 figurer som vektor-PDF med inbäddade typsnitt (B01–B72).
latexmkrc      Inställning för XeLaTeX vid bygge med latexmk.

Alla 69 figurer (65 vektor-PDF i images/ och 4 TikZ-figurer) är infogade
direkt i respektive kapitelfil i chapters/ för att hålla filantalet lågt vid
GitHub-synkronisering i Overleaf (110 filer totalt). Ingen extern
typsnittsinstallation eller Python-körning behövs i Overleaf.

NYTT I VERSION v10 (fulltextförankrad grundomskrivning av bokens två huvudfall)
Version v10 bygger vidare på v09 med 30 nya fackgranskade open-access-artiklar
(totalt 214 referenser, 255 sidor, 69 figurer) som samtliga lästs i fulltext och
källverifierats deterministiskt med sid- och PDF-koordinater (150/150 fält):
- Grundomskrivet akademifall (Metodverkstaden + ny figur B71 i kap. 15):
  från misslyckad syntaktisk teknikpush till perspektivtagande och gränsobjekt
  (Dolmans m.fl., 2022), I-Corps och värdeteori (Duval-Couetil m.fl., 2025;
  Felin m.fl., 2024; Novelli & Spina, 2024), push causation/pull effectuation
  (De Silva m.fl., 2023), låg TTO-kännedom under svenskt lärarundantag
  (Huyghe m.fl., 2016), ERC Proof-of-Concept (Munari & Toschi, 2021), liminalt
  identitetsarbete (Hayter m.fl., 2022), undervisningsnytta (Borah m.fl., 2023)
  och femdelad impact-utvärdering (Reed m.fl., 2021).
- Grundomskrivet skolfall i två parallella spår (Materialverkstaden + ny figur
  B72 i kap. 19): Spår 1 kollegial infrastruktur mot eldsjälsrisk och tapp efter
  introduktionskurser (Sommarström m.fl., 2020, 2021; Oksanen m.fl., 2023;
  Huang m.fl., 2020; Kolho m.fl., 2022; Miço & Cungu, 2023) samt Spår 2
  autentiska elevuppdrag i värdeskapande pedagogik (Bell & Bell, 2020, 2023;
  Cui & Bell, 2022; Lyu m.fl., 2024; Kaya-Capocci m.fl., 2025; Mahmud m.fl., 2022).
- Hållbar TRIZ och AI-kalibrering: kvantitativ LCA-jämförelse för TRIZ vid
  materialsubstitution (Spreafico, 2022) i kap. 17 samt ChatGPT och försämrad
  metakognitiv självkalibrering (Urban m.fl., 2024) i kap. 21 och 32.
