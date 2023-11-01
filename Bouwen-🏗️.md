# Opzetten Eleventy
Ik heb de stappen gevolgd op de [Getting started](https://www.11ty.dev/docs/getting-started/) pagina op 11ty.dev. 

## 1 - Clone
Ik heb de repository van [choices-choices-the-tech-stack-eleventy](https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy) gecloned en geopend in Github desktop en VS code.

## 2 - Install Eleventy
### Create package.json
<img width="732" alt="Scherm­afbeelding 2023-10-17 om 14 32 52" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/8104c4af-b682-4326-adfe-b10eb3fea1a4">
<br>Met de `npm init -y` heb ik een `package.json` aangemaakt.

### Installeer Eleventy
<img width="734" alt="Scherm­afbeelding 2023-10-17 om 14 36 09" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/779d52d9-1a49-436e-9d32-91ce3a19ba04">
<br>Ik heb `npm install @11ty/eleventy --save-dev` in mijn terminal gerund. 
<br>
<img width="792" alt="Scherm­afbeelding 2023-10-17 om 14 37 52" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/38860c07-20d2-4503-a707-625009ec04b6">
<br>Er zijn een aantal dingen geïnstalleerd. Dit is terug te zien in je terminal

## 3 - Run eleventy
<img width="742" alt="Scherm­afbeelding 2023-10-17 om 14 39 32" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/6ec2e154-be20-464c-9d20-46ffe6e6cf4b">
<br> Ik heb `npx @11ty/eleventy` in mijn terminal gerund zoals er in de beschrijving staat.
<br>
<br><img width="721" alt="Scherm­afbeelding 2023-10-17 om 14 42 42" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/ec1cf709-84ce-4030-94f6-c6b1029e8a1d">
<br> Mijn terminal geeft aan dat hij 2 files heeft aangemaakt. Mijn command line ziet er uit zoals in het voorbeeld en geeft ook deze versie aan: (v2.0.1). Dit klopt ook, omdat ik volgens de beschrijving in de nieuwste versie zit.

## 4 - Create some templates
<img width="743" alt="Scherm­afbeelding 2023-10-17 om 14 45 45" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/e768d6da-82fb-4f67-a971-21b187f43e99">
<br> Ik moet 2 commands runnen om 2 nieuwe template bestanden te maken.
<br>Als eerst run ik: `echo '<!doctype html><title>Page title</title><p>Hi</p>' > index.html`
<br>Er is een index.html pagina aangemaakt met deze eigenschappen:
<br><img width="965" alt="Scherm­afbeelding 2023-10-17 om 14 48 38" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/75fc7629-473f-4073-9a62-b0bb64a4ff8f">
<br>
<br> Als 2e run ik: `echo '# Page header' > README.md`
<br> Dit heeft # Page header toegevoegd aan mijn README:
<br><img width="477" alt="Scherm­afbeelding 2023-10-17 om 14 49 59" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/662e8353-2cd2-4e16-a624-b6f68a495265">
<br>
<br> Hierna heb ik opnieuw Eleventy gerund met de volgende command: `npx @11ty/eleventy`
<br> Ik kreeg dit in mijn terminal:
<br><img width="716" alt="Scherm­afbeelding 2023-10-17 om 14 51 58" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/33b103a4-6ee7-4b32-ac63-7eccc58a02e7">
<br> Dit komt overeen met het voorbeeld. We hebben onze twee inhoudssjablonen in de huidige map gecompileerd in de uitvoermap (_site is de standaard).

## 5 - Gaze upon your templates
<img width="760" alt="Scherm­afbeelding 2023-10-17 om 14 53 53" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/8355eb64-d5cb-48d5-935f-a3331accfb85">
<br> Ik heb `npx @11ty/eleventy --serve` gerund om een lokale webserver op te starten.
<br> Ik kreeg dit in mijn terminal, net zoals het voorbeeld:
<br><img width="738" alt="Scherm­afbeelding 2023-10-17 om 14 55 34" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/97d9d5c7-9c1d-46a1-b889-f34ed8617eeb">
<br>Ik heb deze localhost geopend en ik kreeg het volgende te zien:
<br><img width="116" alt="Scherm­afbeelding 2023-10-17 om 14 56 31" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/adba1ab3-a731-4221-944a-bae4209b75ac">
<br> Er word in de uitleg geschreven dat Eleventy de versie automatisch refreshd als je iets hebt aangepast. Erg handig dus!

## 6 - Put it online (optional)
<img width="767" alt="Scherm­afbeelding 2023-10-17 om 14 58 31" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/30bd2157-079d-47a7-b635-4d27a46962e0">
<br>Je kunt er voor kiezen om je website online te zetten. Ik ga dit proberen om te testen of het me lukt.
<br> Ik ben naar [netlify.drop](https://app.netlify.com/drop) gegaan. Hier kreeg ik het volgende te zien:
<br><img width="1437" alt="Scherm­afbeelding 2023-10-17 om 15 00 40" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/09e54d6c-c773-40e1-85bb-cf41d7ed23bb">
<br>Ik heb de _site file binnen mijn project erin gesleept. Dit is gelukt! Ik kreeg een bevestiging in mijn scherm:
<img width="1435" alt="Scherm­afbeelding 2023-10-17 om 15 02 23" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/c1886e27-ba98-4ece-be8b-b6c124d78bf2">
<br> 🌐 Hier is mijn [live site](https://heartfelt-frangollo-265f8e.netlify.app/) te zien. Helaas update hij niet automatisch als je iets via github hebt gepusht.. Misschien kan ik hier nog iets voor bedenken.


## 7 - Continue learning..
<img width="740" alt="Scherm­afbeelding 2023-10-17 om 15 03 54" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/8712c709-06cb-4f22-afc1-267dd9cd8048">
<img width="646" alt="Scherm­afbeelding 2023-10-17 om 15 05 06" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/7a544b1a-92ce-4be7-8719-2856a2b0637c">
Ik kan nu met deze vervolgstappen aan de slag.

# Alt attribuut
Mees (de opdrachtgever van SPATwater) heeft aangegeven dat hij de website graag hoog wilt laten scoren op het gebied van SEO. Hier heeft goede code ook invloed op.

Om te testen hoe hoog de huidige website scoort op het gebied van SEO heb ik de site door de Ligthouse test gehaald. Uit deze test bleek een score van 92. Dit is best hoog, maar het kan nog beter.

De test gaf aan dat dit verbeterd kan worden als je ALT-attributen gebruikt bij je images. Deze informatie heb ik bewust mee genomen naar deze sprint.

[<img width="360" alt="Scherm­afbeelding 2023-11-01 om 15 28 14" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/51b6138b-ea95-45e7-a624-ea9564436f1c">](https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/blob/eca3724d629847ffb0c30e272b0df5bc0a18a346/src/index.md?plain=1#L23)
Bron: https://dev.to/stephencweiss/markdown-image-titles-and-alt-text-5fi1

Mijn bron geeft aan dat de code binnen de geblokte haakjes je alt tag is. Dit heb ik dus een duidelijke naam gegeven die gaat over de afbeelding.

<img width="672" alt="Scherm­afbeelding 2023-11-01 om 15 26 56" src="https://github.com/Maaike0904/choices-choices-the-tech-stack-eleventy/assets/112861144/a79e19cf-c43b-44f6-8368-2749d0034e59">

Je zou ook een titel aan een afbeelding kunnen geven door de volgende haakjes te gebruiken "". Dit heb ik niet gedaan





