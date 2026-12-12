KREATIV PROBLEMLÖSNING I AKADEMI OCH SKOLA – v08
Overleaf- och GitHub-paket (triz-overleaf), december 2026

KOPPLA TILL OVERLEAF VIA GITHUB
1. Välj New Project > Import from GitHub i Overleaf och välj triz-overleaf.
2. Kontrollera att Compiler är inställd på XeLaTeX (styrs även av latexmkrc).
3. Kontrollera att Main document är main.tex och välj Recompile.

INNEHÅLL
main.tex       Bokens huvudfil.
chapters/      Förord, 34 kapitel, fem appendix och 128 referenser (inkl. bildtexter och 4 TikZ-figurer).
images/        58 figurer som vektor-PDF med inbäddade typsnitt (B01–B65).
latexmkrc      Inställning för XeLaTeX vid bygge med latexmk.

Alla 62 figurer (58 vektor-PDF i images/ och 4 TikZ-figurer) är infogade
direkt i respektive kapitelfil i chapters/ för att hålla filantalet nere vid
GitHub-synkronisering i Overleaf. Ingen extern typsnittsinstallation eller
Python-körning behövs i Overleaf.

Version v08 fördjupar forskningsdelen (kap. 25–32) med 2024–2026 års nyaste
empiriska forskning om TRIZ, generativ AI och kreativ problemlösning (27 nya
granskade källposter, inkl. motexempel, metaanalyser, LLM-bedömarbias samt
begreppsbilden B65 i kapitel 32).

REDIGERA
Redigera brödtext, bildtexter och tabeller i chapters/.
main.tex styr omslag, innehållsförteckning, bildförteckning och disposition.
Bildernas PDF-filer i images/ kan ersättas med nya filer med samma namn.
