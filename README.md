# Årshjul – gratis verktyg för att skapa, visa och dela årshjul

**Bygg ditt eget årshjul direkt i webbläsaren.** Planera aktiviteter, ansvar och återkommande händelser över året, och exportera till PowerPoint, PDF, Excel eller bild. Allt finns i en enda HTML-fil. Du behöver inte installera något eller skapa något konto.

**➡ Öppna verktyget:** https://kristian-dahlen.github.io/Arshjul/

*Årshjul (arshjul) är fri programvara med öppen källkod under GPL-3.0. Verktyget passar verksamhetsplanering, budgetår, kommunikationsplaner, förvaltningar, föreningar och team som vill ha en visuell årsöversikt.*

## Det här kan du göra

**Bygga hjulet**
- Skapa egna **ringar**, till exempel Ledning, Ekonomi, Verksamhet och Kommunikation. Ge varje ring ett namn och en färg, och ändra ordning med pilarna.
- Lägg till **aktiviteter** med namn, ring, start- och slutdatum, ansvarig och anteckningar.
- Ge en aktivitet **egen färg** om den ska sticka ut.
- Aktiviteter som överlappar i samma ring delas upp automatiskt, så att inget hamnar ovanpå något annat.
- Klicka på en aktivitet i hjulet eller i listan för att redigera den.

**Anpassa visningen**
- **Veckonummer** enligt ISO 8601, som du kan slå på eller av.
- **Markering av dagens datum** i hjulet.
- Välj **textriktning** för aktiviteternas texter: automatisk, aldrig vänd eller alltid vänd.
- **Mörkt och ljust tema.** Verktyget följer din webbläsares inställning, och du kan växla manuellt.

**Fortsätta år efter år**
- **Skapa nästa år** med ett klick. Du väljer vilka aktiviteter som följer med och om datumen ska flyttas till *samma datum* eller *samma vecka och veckodag*.
- Markera aktiviteter som **återkommande** så är de förvalda när du skapar nästa år.
- Du kan behålla eller rensa ansvarig och anteckningar, och spara en kopia av nuvarande år först.
- **Töm årshjul** rensar alla ringar och aktiviteter. Det går att spara en kopia först.

**Spara och dela**
- **Spara och läs in JSON.** Din plan sparas som en .json-fil som du kan ta backup på, flytta mellan datorer eller skicka till en kollega.
- Verktyget **sparar automatiskt i webbläsaren** medan du arbetar. Spara ändå en JSON-fil regelbundet, eftersom automatiskt sparade uppgifter försvinner om du rensar webbläsarens data.

## Exportera årshjulet

| Format | Innehåll |
|---|---|
| **PowerPoint (.pptx)** | Helhetsbild, en bild per månad och en aktivitetstabell |
| **PDF (.pdf)** | Helhetsbild, en sida per månad och en aktivitetstabell |
| **Excel (.xlsx)** | Aktivitetslista med veckonummer och antal dagar, plus en flik för ringar |
| **Bild (.jpg)** | Högupplöst bild av hela hjulet |
| **Iframe-kod** | Kod som du klistrar in på din egen webbsida eller intranät (se nedan) |
| **Fristående HTML-sida** | En färdig sida med hjulet, redo att läggas på en webbplats |

Du kan välja **ljus bakgrund vid export**, vilket passar utskrift. Du kan också välja om PDF och PowerPoint ska innehålla **en bild för varje månad**.

> **Obs!** Export till PDF, Excel och PowerPoint använder tre öppna programbibliotek (jsPDF, ExcelJS och PptxGenJS) som hämtas när sidan öppnas. Du behöver därför vara uppkopplad till internet för att exportera.

### Publicera årshjulet på en webbsida

Under **Exportera → Iframe-kod för publicering** väljer du hur hjulet ska visas:

1. **Förstora i ny flik.** Hjulet öppnas i helskärm i en ny flik.
2. **Förstora i fönster.** Hjulet öppnas stort ovanpå din sida.
3. **Bara iframe.** Det enklaste alternativet, som fungerar även där skript blockeras.

Klistra in koden där hjulet ska visas. Koden innehåller hela hjulet, så om du ändrar något i verktyget måste du kopiera koden på nytt. Hjulet innehåller även en textlista över aktiviteterna för skärmläsare.

## Kom igång på två minuter

1. Öppna verktyget via länken ovan. Det startar med ett exempelhjul som du kan ändra eller tömma.
2. Ändra titel och år högst upp.
3. Skapa dina **ringar** och lägg till dina **aktiviteter**.
4. **Spara JSON** för att behålla din plan.
5. **Exportera** när du vill dela eller presentera.

## Vanliga frågor

**Kostar det något?**
Nej. Verktyget är gratis och har öppen källkod.

**Skickas mina uppgifter någonstans?**
Nej. Dina ringar och aktiviteter ligger bara i din egen webbläsare och i de filer du själv sparar. Det enda som hämtas utifrån är exportbiblioteken.

**Var sparas mitt årshjul?**
Automatiskt i webbläsaren på den dator du använder, och som en JSON-fil när du väljer *Spara JSON*. Använd JSON-filen för att flytta planen till en annan dator eller webbläsare.

**Kan flera personer arbeta i samma årshjul?**
Inte samtidigt. Skicka JSON-filen mellan er, eller exportera till Excel eller PowerPoint för gemensam bearbetning.

**Kan jag ladda ner verktyget och köra det lokalt?**
Ja. Ladda ner filen `index.html` från det här förvaret och öppna den i din webbläsare.

**Fungerar det på mobil?**
Ja, layouten anpassar sig efter skärmstorleken. Planering och redigering är dock bekvämast på dator eller surfplatta.

## Lämna förbättringsförslag

Har du en idé eller har du hittat ett fel?

1. Gå till fliken [**Issues**](../../issues) högst upp på den här sidan.
2. Klicka på **New issue** och välj mall: förslag eller felanmälan.
3. Beskriv vad du vill kunna göra eller vad som hände.

Du behöver ett gratis GitHub-konto. Vill du föreslå en ändring i koden kan du skicka en *pull request*.

**Tänk på integriteten.** Lägg inte in personuppgifter eller interna uppgifter i ärenden, skärmbilder eller JSON-filer du bifogar. Allt i ett publikt ärende kan alla läsa.

## Teknik

- En enda fristående HTML-fil med inbyggd CSS och JavaScript.
- Hjulet ritas som skalbar vektorgrafik (SVG).
- Export med [jsPDF](https://github.com/parallax/jsPDF), [ExcelJS](https://github.com/exceljs/exceljs) och [PptxGenJS](https://github.com/gitbrent/PptxGenJS), alla med MIT-licens.
- Stöd för tangentbordsnavigering, skärmläsare och inställningen för minskad rörelse.

## Licens

Programmet är licensierat under **GNU General Public License version 3 eller senare (GPL-3.0-or-later)**. Du får använda, studera, ändra och sprida det. Ändrade versioner som du sprider vidare ska också släppas under samma licens. Se filen [LICENSE](LICENSE).

## Sökord

årshjul, arshjul, årshjul mall, skapa årshjul, gratis årshjul, årshjul verksamhetsplanering, årsplanering, verksamhetsår, aktivitetsplan, årsöversikt, årshjul PowerPoint, årshjul Excel, årshjul PDF, årshjul kommun, årshjul förvaltning, årshjul förening, årscykel, planeringshjul, öppen källkod
