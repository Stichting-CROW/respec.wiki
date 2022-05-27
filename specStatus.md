`specStatus` geeft de status van het document aan. Er zijn twee categorieën statussen:

- publicaties met consultatie vóór vaststelling
  - `PFB`, `NP`: Projectbeschrijving, projectvoorstel. Naar verwachting zelden gebruikt.
  - `WD`: Werkdocument, laatste versie in bewerking van de werkgroep.
  - `CR`, `PR`, `OR`: Versies voor verschillende reviewstadia (ter Consultatie, ter vaststelling, tervisielegging), te gebruiken naar wens van werkgroep
  - `DEF`: De definitieve, vastgestelde versie van het document.
  - `REPL`: Er is een nieuwer en beter document beschikbaar dat de kennis in het onderhavige vervangt.
  - `RESC`: De kennis in het onderhavige is dusdanig verouderd, dat het niet meer gebruikt zou moeten worden.
  - `RQR`: De kennis in het onderhavige is mogelijk verouderd. Er moet bepaald worden of vernieuwing noodzakelijk is.
- publicaties zonder consultatie vóór vaststelling
  - `DOC`: Basis-type, zonder connotaties of speciale vereisten.
  - `LD`: Levend document: een document dat voortdurend veranderd kan worden, maar wel geïmplementeerd kan worden.
  - `DRAFT`: Werkdocument: een document dat voortdurend veranderd wordt, maar niet geïmplementeerd zou moeten worden.
  - `IR`: Referentieversie, t.b.v. bijv. een review. 
  - `REG`: Register, zoals bijv. van cursusdeelnemers, implementaties, etc.

Bij `CR`, `PR`, `OR`, `IR` moet bij **`reviewDateEnd`** een datum aangegeven worden: dat is de daarom tot wanneer reviewcommentaar doorgegeven kan worden.

In `specType` geef je het soort document aan. (Niet verplicht).

