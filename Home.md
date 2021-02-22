Met ReSpec maak je online gestructureerde documentatie. 
Bijvoorbeeld over datastandaarden of gegevenprofielen.

## Architectuur ReSpec

De ReSpec-publicatie-architectuur bij CROW bestaat uit drie repositories.

1. [stichting-crow.github.io][ghio-repo]  
   Configureerbare startpagina voor standaarden en technische documenten. 
1. [respec][respec-repo]  
   Host de ReSpec JavaScript-code.
1. [respec-design][tr-design-repo]  
   Host ook ondersteunende bestanden (CSS) voor ReSpec.
1. [respec-template][template-repo]  
   Bevat een sjabloon om snel een specificatie in CROW-ReSpec-stijl te maken.
   Dit sjabloon wordt gekopieerd naar nieuwe repos waarin de specificaties zelf komen.

[ghio-repo]: https://github.com/stichting-crow/stichting-crow.github.io
[respec-repo]: https://github.com/stichting-crow/respec
[template-repo]: https://github.com/stichting-crow/respec-template
[tr-design-repo]: https://github.com/stichting-crow/respec-design

GitHub Pages maakt eerst de pagina's en subpagina's van stichting-crow/stichting-crow.github.io.
Vervolgens overschrijft het de pagina's en subpagina's die uit andere repo's komen (die GitHub Pages aan hebben staan).

## Hoe werken met `Stichting-CROW/respec`

Deze versie van `w3c/respec` is aangepast voor CROW.
Met titels in het Nederlands en opmaak volgens de huisstijl.

Zie voor [uitleg van ReSpec](http://respec.org) aldaar.

## Aanpassingen

Er zijn enkele aanpassingen gedaan op ReSpec voor CROW. 
Configuratie-opties die specifiek voor W3C-processen zijn bijvoorbeeld weggehaald. 
De pagina's in de zijbalk beschrijven de configuratieopties.
