Allt innehåll för "I rörelse" kan ändras med hjälp av DjangoAdmin-verkyget: /admin/i_rorelse/

Strukturen i DjangoAdmin återspeglar strukturen i användargränssnittet. Strukturen ser ut såhär:

```
|- Stories (t.ex. "Areej", "Anders Nilsson", "Kenneth", ...)
   |- Chapters (t.ex. "Flytten till Göteborg", "De va bestämt att ja skulle ta över farmen", ...)
      |- Markers (t.ex. "Syrien", "Järpen", "Sydney", "Kapstaden", "Göteborg", "Minnesota")
```

En story (t.ex. Berättelsen av Areej) innehåller flera kapitel/chapters. Ett kapitel är en "station" på kartan med ett visst stycke text. Ett kapitel kan defineras med noll, en eller flera "markers" dvs. punkter på kartan. Om ett kapitel inte har några markers, så måste den innehålla minst ett *område* (GEOJson-Overlay), t.ex. ett land.

Det är bäst att alltid börja med att klicka på **Stories** först och ändra allt därifrån, även *chapters* och *markers*:

![](https://vcs.its.uu.se/isof-devs/i-rorelse-storymaps/raw/master/wiki-images/001.PNG)

Ändra en befintlig *story* eller lägg till en ny:
![](https://vcs.its.uu.se/isof-devs/i-rorelse-storymaps/raw/master/wiki-images/002.PNG)

## Story - formulär
| Fält     | Förklaring, exempel      |
|----------|--------------------------|
| Title    | Berättelsens rubrik      |
| Subtitle | Berättelsens underrubrik |
|Basemap Tiles| Vilken bakgrundskarta ska användas? Exempel på möjliga kartor finns på [https://leaflet-extras.github.io/leaflet-providers/preview/](https://leaflet-extras.github.io/leaflet-providers/preview/) |

