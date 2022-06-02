Met ReSpec maak je online gestructureerde documentatie.
Bijvoorbeeld over datastandaarden of gegevenprofielen.

## Architectuur ReSpec

De ReSpec-publicatie-architectuur bij CROW bestaat uit deze repositories.

1. [stichting-crow/stichting-crow.github.io][stichting-crow.github.io]

   Configureerbare startpagina voor standaarden en technische documenten.
   `docs.crow.nl` is geconfigureerd als de URL voor deze voorkant.

1. [stichting-crow/respec][respec]

   Host de ReSpec JavaScript-code, met een Stichting-CROW profiel.
   Laad deze met `https://cdn.jsdelivr.net/gh/stichting-crow/respec@latest/builds/respec-stichting-crow.js`.

1. [stichting-crow/respec-design][respec-design]

   Host ook ondersteunende bestanden (CSS) voor ReSpec, met aanvullingen voor het Stichting-CROW profiel.

1. [stichting-crow/respec-repo-template][respec-repo-template]

   Bevat een _GitHub-repository_-sjabloon om snel een specificatie in CROW-ReSpec-stijl te maken.
   Dit sjabloon wordt gekopieerd naar nieuwe repos waarin de specificaties zelf komen.
   Het werkt samen stichting-crow/respec-document-template.

1. [stichting-crow/respec-document-template][respec-document-template]

   Bevat het _cookiecutter_-sjabloon om snel een specificatie in CROW-ReSpec-stijl te maken.
   Dit sjabloon wordt uitgevoerd bij bestaande of nieuwe repositories, door middel van _GitHub Actions_.

1. [stichting-crow/respec-workflows-template][respec-workflows-template]

   Bevat het _cookiecutter_-sjabloon voor de GitHub Actions workflows.
   Dit sjabloon wordt uitgevoerd bij nieuwe repositories, door stichting-crow/respec-repo-template.
   In bestaande repo's kan het helpen met het upgraden naar de laatste stand der automatisering.

[stichting-crow.github.io]: https://github.com/stichting-crow/stichting-crow.github.io
[respec]: https://github.com/stichting-crow/respec
[respec-repo-template]: https://github.com/stichting-crow/respec-repo-template
[respec-design]: https://github.com/stichting-crow/respec-design
[respec-document-template]: https://github.com/stichting-crow/respec-document-template
[respec-workflows-template]: https://github.com/Stichting-CROW/respec-workflows-template

## Aanpassingen

Er zijn enkele aanpassingen gedaan op ReSpec voor CROW.
Configuratie-opties die specifiek voor W3C-processen zijn bijvoorbeeld weggehaald.
De pagina's in de zijbalk beschrijven de configuratieopties.
