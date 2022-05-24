Met ReSpec kun je je specificaties schrijven in HTML of met Markdown.
Markdown heeft enkele primitieven die de `<haken>` opmaak van HTML wat eenvoudiger maakt, maar uiteindelijk wordt Markdown ook in HTML gecompileerd.
Je kunt ook HTML-codes in Markdown gebruiken, als er bijvoorbeeld `<dfn>` definities opgemaakt moeten worden: dat kent Markdown niet.

Dit is een samenvatting van wat beschreven staat op [respec.org/docs/](https://respec.org/docs/).

# Structurele/semantische opmaak

## Kopjes en paragrafen

Paragrafen maak je door een lege witregel tussen tekst te zetten.
Kopjes maak je door voor een regel een `#` te zetten.
Het volgende niveau kopje maak je met een `##`, etc.

```
## Kopjes en paragrafen.

Paragraaf 1. Hier gaan we het niet hebben over vlees.

Paragraaf 2. Hier gaan we het niet hebben over vis.
```

## Lijsten

Er zijn drie soorten lijsten in HTML:
`ol` (geordend),
`ul` (ongeordend),
`dl` (definitielijst).
In de eerste twee kun je ook sublijsten aangeven, door de sublijst in te laten springen met drie spaties.

```md
1. De geordende lijst schrijf je
1. met punten achter een cijfer.
1. Het daadwerkelijke getal maakt
4. niet uit.
```

```md
- Een ongeorderdende lijst
- heeft streepjes of sterretjes
- als herkenningsteken.
```

```html
<dl>
<dt>Term in een definitielijst
<dd>Dit is de betekenis van de term.
<dt>Volgende term
<dd>Diens betekenis
</dd><!-- De laaste dd (definitie) moet je afsluiten met </dd> -->
</dl>
```

## Tabellen

## Code

## Links en verwijzingen

# Presentationele opmaak

| Markdown                    | Resultaat                  |
| --------------------------- | -------------------------- |
| `**vetgedrukt**, _cursief_` | **vetgedrukt**, _cursief_. |
```
