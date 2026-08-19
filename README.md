# Dekka — demo

Forsikringsplattform for norske forbrukere: henter alle polisene dine — privat, jobb,
fagforening og kredittkort — finner hullene og overlappene, og svarer på spørsmål om
dekning med det faktiske vilkårspunktet ved siden av svaret.

- **Prøv appen:** https://oleemil.github.io/dekka-demo/app/
- **Se alle 34 skjermene:** https://oleemil.github.io/dekka-demo/

Alle data er syntetiske og merket DEMODATA i appen. Ingen ekte persondata.

## Om denne demoen

Appen er en Next.js-app med serverkomponenter. GitHub Pages serverer bare filer, så
demoen er en statisk eksport: hver av de 102 rutene finnes som en ferdig HTML-fil, og
URL-parametrene leses i nettleseren i stedet for på serveren. All dekningslogikk er rene
funksjoner over syntetiske data, så svarene er de samme.

Bytt husholdning med `?h=ine-sofie`, `?h=familien-hauge`, `?h=kristoffer` eller
`?h=student-amina`.

Kildekoden ligger i et privat repo.
