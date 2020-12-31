Naast het `index.html`-bestand, bevindt zich een `config.js`-bestand. 
Dit configuratiebestand bevat alle metadata nodig om de ReSpec weer te geven. 

```js
var respecConfig = 
{
  ...
}
```

De waardes in bovenstaande notatie worden hieronder beschreven. 

- Datums zijn altijd in omgekeerde volgorde: `JJJJ-MM-DD`.
- Velden met een sterretje* zijn verplicht.

Veld|Waarde|Opmerkingen
|--|--|--|
subtitle |string|ondertitel
**Status en type**|
specType* |string|[zie specType](specType.md)
specStatus |string|[zie specStatus](specStatus.md)
specStatusHist |string|[zie specStatusHist](specStatusHist.md)
**Verwijzingen**|
shortName* |string|korte naam van het document
pubDomain* |string|korte naam van het project cq. van de repo
publishDate |date|publicatiedatum van deze versie
**Bronvermelding**|
editors* |list\[Person]|Een subobject met een `name` is verplicht. Redacteurs zijn gebruikelijker dan auteurs. [zie respec/Person][Person]
authors |list\[Person]|Een subobject met een `name` is verplicht. Redacteurs zijn gebruikelijker dan auteurs. [zie respec/Person][Person]
**Meedoen**|
github | string|verwijzing naar GitHub repo waar dit document zich bevindt. Wanneer in deze repo geen commentaar wordt bijgehouden, voeg dan ook `issueBase` en `pullsBase` toe.
issueBase | string|verwijzing naar URL voor commentaar. Automatisch ingevuld aan de hand van `github`.
pullsBase | string|verwijzing naar URL voor wijzigingsvoorstellen. Automatisch ingevuld aan de hand van `github`.
**Levensloop**|
previousPublishDate |date|publicatiedatum van voorgaande document. Verplicht bij `specStatus == api, im`
previousStatus |date|specStatus van voorgaande document. Verplicht bij `specStatus == api, im`
replacement |string|verwijzing naar vervangende versie. Verplicht wanneer `specStatusHist == repl`.

[Person]: https://respec.org/docs/#person
