# Definitie van een objecttype, met een eigenschap

```md
## <dfn>`eigenschap`

Beschrijving van de eigenschap.

## <dfn>`Objecttype`

Beschrijving van het objecttype.

| Relaties       | Verplicht | Opmerkingen     |
| -------------- | --------- | --------------- |
| [=eigenschap=] | 0..1      | Niet verplicht. |
```

# Afbeeldingen

## Eenvoudige afbeelding, zonder titel

```md
![Omschrijving van de afbeelding](pad/naar/de-afbeelding.svg)
```

## Afbeelding met titel (caption)

```html
<figure id="fig-vijgen">
  <img src="vijgen.svg" alt="Twee opengesneden vijgen, met de tekst 'fig'" />
  <figcaption>Twee vijgen</figcaption>
</figure>
```

Verwijs naar figuren met het `id`, met `[[[#fig-vijgen]]]`.

Een lijst van figuren genereert Respec op de plek van `<section id="tof"></section>`.

Een figuur die naast de tekst moet staan, en niet tussen paragrafen, start met `<figure class="sidefigure" ...`.
