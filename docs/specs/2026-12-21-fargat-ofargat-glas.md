# Spec: Färgat och ofärgat glas

Status: godkänd, 2026-12-21.

## Bakgrund

Flera källor har separata kärl eller tömningar för färgat och ofärgat glas (NSR, Borlänge, Telge, Appbolaget/Kristianstad, Roslagsvatten och fler). Sopor slog ihop dem till fraktionen `glas`, så användaren såg inte vilket glaskärl som skulle ut. Har de olika hämtdagar blev det två rader med samma namn.

## Beslut

- Två nya fraktioner, `glas-farg` ("Färgat glas") och `glas-ofarg` ("Ofärgat glas"), bredvid `glas`. `glas` finns kvar för källor som inte skiljer dem åt ("Glas", "Blandglas", delade kärl som "Glas/Metall").
- Id:n är fasta när de är publicerade (regel 3). Nya fraktions-id är tillåtna i v1 (`docs/api.md`, Stabilitet i v1).
- `mapWasteType` (`src/server/fractions-map.ts`) läser färg ur källans text: `Färgat glas`, `Ofärgat glas`, `Glasförp.färg`, `Glasförp.ofärg`, `Glas färgat`, `Glas ofärgat`. Mönstret för ofärgat prövas först, eftersom "färg" ingår i "ofärg". Texten med bara "Glas" blir som förut `glas`.
- Uppsalas koder i flerfackskärlens beskrivning: `GF` ger `glas-farg` och `GO` ger `glas-ofarg`. Tolkningen bygger på kodernas namn (glas färgat och glas ofärgat) och är inte bekräftad av Uppsala Vatten.
- Färgerna är nya tokens (`--frac-glas-farg`, `--frac-glas-ofarg`, ljust och mörkt) och ikonen är glasets. Namnet står alltid bredvid färgen, så färgen är inte det enda som skiljer dem. Designen (`docs/design/sopor-design.pen`) är inte uppdaterad. Färgerna är tokens i `theme.css` tills den är det.
- Sorteringen `order` är 3,1 och 3,2: direkt efter `glas`.

## Följder för konsumenter

- En källa som tidigare gav `glas` ger nu `glas-farg` och `glas-ofarg`. Kalendern (ICS) byter titel (`Sopor: Färgat glas + Ofärgat glas`), men UID:n (`<adress-id>-<datum>@sopor.hardyson.se`) är oförändrade.
- **Home Assistant** läser fraktionerna ur svaret och klarar nya id utan ändring.
- **Homey:** inställningarna får två nya kryssrutor (`visa_glas-farg`, `visa_glas-ofarg`, `ingar_glas-farg`, `ingar_glas-ofarg`). `Glas` gäller allt glas, så att ett kärl eller en dold fraktion som valdes före ändringen fortsätter gälla (`settingIs` i `lib/schedule.mts`). Kärlets ikon och widgetens färg för de nya id:na är glasets. Appen släpps med `npm run release`.

## Tester

- `mapWasteType`: varje textform ovan, plus `Glas`, `Glasförp.` och `Glas/Metall` som förblir `glas`.
- Käll­testerna (EDP/Uppsala, Borlänge, Telge, Appbolaget, `check-source`) förväntar sig de nya id:na.
- `theme.test.ts`: tokens finns i båda lägena och registrets färg stämmer med sajten.
- Homey: `binFractions` med `ingar_glas` ger alla tre, och kärlsikonen för de nya id:na.
