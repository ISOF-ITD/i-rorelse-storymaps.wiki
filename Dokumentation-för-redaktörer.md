Allt innehåll för "I rörelse" kan ändras med hjälp av DjangoAdmin-verkyget: Adressen är **/admin/i_rorelse/**

Strukturen i DjangoAdmin återspeglar strukturen i användargränssnittet. Strukturen ser ut såhär:

```
|- Stories ("Berättelser", t.ex. "Areej", "Anders Nilsson", "Kenneth", ...)
   |- Chapters ("Kapitel", t.ex. "Flytten till Göteborg", "De va bestämt att ja skulle ta över farmen", ...)
      |- Markers ("Markörer", t.ex. "Syrien", "Järpen", "Sydney", "Kapstaden", "Göteborg", "Minnesota")
```

En story (t.ex. Berättelsen av Areej) innehåller flera kapitel/chapters. Ett kapitel är en "station" på kartan med ett visst stycke text. Ett kapitel kan defineras med noll, en eller flera *markers* dvs. markörer/punkter på kartan. Om ett kapitel inte har några markers, så måste den innehålla minst ett *område* (GeoJSON-Overlay), t.ex. ett land.

Det är bäst att alltid börja med att klicka på *Stories* först och ändra allt därifrån, även *chapters* och *markers*:

![](https://github.com/ISOF-ITD/i-rorelse-storymaps/raw/master/wiki-images/001.PNG)

Ändra en befintlig *story* eller lägg till en ny:

![](https://github.com/ISOF-ITD/i-rorelse-storymaps/raw/master/wiki-images/002.PNG)

## Story - formulär

| Fält     | Förklaring      |
|----------|--------------------------|
| Title    | Berättelsens rubrik      |
| Subtitle | Berättelsens underrubrik |
|Basemap Tiles| Vilken bakgrundskarta ska användas? Exempel på möjliga kartor finns på [https://leaflet-extras.github.io/leaflet-providers/preview/](https://leaflet-extras.github.io/leaflet-providers/preview/) <br/> Måste vara i formatet `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`|
|Draft| Det går att lägga till status "draft" på en berättelse. Då visas den inte på startsidan. Man kan fortfarande titta på berättelsen om man skriver in dess adress direkt i adressraden. Adressen genereras utifrån berättelsens **Title**, stora bokstäver blir små, mellanslag blir till streck (`-`) och andra tecken tas bort (t.ex `(`,`)` ), `åöäü` blir `aoau`.|
| **Advanced** | |
| Author Name, Author Email or Website | Uppgifterna används i det nedre högra hörnet på kartan |
| Narrative Background Color, Narrative Text Color, Narrative Link Color, Active Chapter Background Color | Specialfärginställningar för alla kapitel resp. det aktiva kapitlet |
| Media Container Height | Bildernas (om bilder används) maximala höjd i pixlar. 200 är standard |
| Pixels after final chapter | Tomrum efter sista kapitlet |

## Chapters - formulär

De olika kapitlen kan läggas till och ändras direkt här i varje story, utan att behöva navigera bort från en berättelse. OBS: För markörerna: Först kan du bara definiera namnen på markörerna och senare ange exakt position (se "markers" i tabellen).

| Fält | Förklaring |
|------|------------|
|Title | Kapitlets rubrik |
| Description | Kapitlets text |
| **Media** | Lägg till en bild eller en film i kapitlet. Bilder laddas upp till bildarkivet i SiteVision, länken till bilden klistras in här. |
| **Advanced** | |
| Zoom | Zoom-värde, från 0 (hela jorden) och uppåt, dvs ju närmare marken desto högre värde. Behövs bara om kapitlet bara har **en** markör. Annars beräknas zoom-nivån automatiskt genom att zooma in på det högsta värdet där alla markörer/overlays fortfarande är synliga. |
| Overlay | Här går det att lägga en karta över bakgrundskartan, t.ex. en historisk stadsplan (t.ex. från [mapwarper.net](https://mapwarper.net/maps/geosearch) eller bara en annan Basemap (se avsnitt **Basemap Tiles** i **Chapter**-tabellen). <br/> Måste vara i formatet `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`. |
| Overlay transparency | Hur transparent ska overlay vara? Värde mellan 0 och 1 |
| GeoJSON Overlay | Markera ett land eller flera länder på kartan. Listan ska vara på engelska (eller använda landskoder), det går också bra att använda namn på US-stater. Några exempel: `Syria, Saudi arabia, SE` (Syrien, Saudi Arabien, Sverige), `Spain` (Spanien), `CAN,Minnesota` (Kanada, Minnesota). Se [listan över möjliga värden ](../L%C3%A4nder-och-stater)|
| GeoJSON Feature Properties | styling på GeoJSON Overlay. exempel: `weight:5; fillColor:orange` |
| **Markers** | För att lägga till en eller flera markörer, lägg först till önskad antal markörer och skriv in namnen på markörerna (t.ex. ortsnamn), sedan klicka på "spara och fortsätt redigera" längst ner på sidan. Efter det är det möjligt att lägga till markörernas position genom att klicka på "Ändra": ![](https://github.com/ISOF-ITD/i-rorelse-storymaps/raw/master/wiki-images/004.PNG) <br/> |

## Markers - formulär

| Fält | Förklaring |
|------|------------|
| Location name | Namn på markören |
| Location | Markörens position på kartan (Longitude och latitude). Använd sökfältet och/eller kartan för att placera markören på kartan. |
| Style | möjliga värden:<br/> `Location` Markören visas på kartan tillsammans med namnet på markören (från fältet *Location name* <br/> `Plain` Endast markören visas på kartan utan etikett <br/> `Hidden`: Ingen markör visas, men kartan centreras ändå till den valda punkten. |
| Marker color | Ange färgkod för att ändra markörens färg |