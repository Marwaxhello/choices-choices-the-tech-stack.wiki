## Vue3 en Dato.

Ik begon met het verkennen van frameworks en headless-cms door te zoeken in de Jamstack-context. Daarna heb ik een aantal video's bekeken met betrekking tot Vue.js. Vervolgens ben ik begonnen met coderen. Als eerste heb ik alles geïnstalleerd door te kijken hoe ik dat moet doen op de Vue's installatiewebsite. Dit heb ik allemaal in mijn terminal uitgevoerd ⬇️.

## Quick Start: Instalatie

#### Vue3

Als eerste ben ik naar de [Vue-website](https://vuejs.org/guide/quick-start.html#creating-a-vue-application) gegaan om wat informatie over Vue te lezen.

<img width="500" alt="Screenshot 2023-10-30 at 09 12 13" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/fc7650ce-86c4-4a6e-8d87-25856ed5a8b8">

Daarna ben ik begonnen met de stappen te volgen in mijn terminal om Vue te installeren.

<img width="500" alt="Screenshot 2023-10-30 at 09 12 31" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/4864fc07-0ce2-43b9-95ba-d169b4d52f0a">

En nadat ik dit in mijn terminal had ingevoerd, was mijn installatie succesvol en was Vue geïnstalleerd.

<img width="500" alt="Screenshot 2023-10-30 at 09 19 42" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/d9971132-bf69-440b-818a-3fa31e8ad419">

Nadat ik Vue had geïnstalleerd, heb ik alles uit de map "vue-project" gehaald en die map verwijderd. Vervolgens ben ik gaan kijken waar ik moest werken en waar alles zich bevond, eigenlijk een beetje de code gaan analyseren en proberen te begrijpen wat er allemaal gebeurde. Daarna ben ik begonnen met het installeren van mijn headless-cms, DatoCMS.

#### Dato

Als eerste ben ik naar [datocms.com](https://www.datocms.com/docs/vue) gegaan en begon ik met het volgen van de stappen om mijn headless-cms te installeren (hiervoor heb ik een gratis account aangemaakt bij Dato).

<img width="500" alt="Screenshot 2023-10-30 at 16 52 05" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/892d2a97-530f-4346-a4ed-5874c8683592">

Hier zag ik dat ik een [omgevingsvariabele moet gebruiken die begint met VITE_](https://vitejs.dev/guide/env-and-mode.html), zodat deze statisch wordt ingesloten in het client-bundel. Vite is een buildtool voor Vue: degene die we zojuist hebben gebruikt om de app aan te maken met create-vue. Om te voorkomen dat geheimen worden blootgesteld in het client-bundel, zijn alleen variabelen met de prefix VITE_ beschikbaar aan de voorkant.

Om de API-token te maken voor een DatoCMS-project, ging ik naar de sectie "Instellingen > API Tokens" en ik zorgde ervoor dat ik alleen toestemming geeft om toegang te krijgen tot de Content Delivery API.

Hier kun je mijn code zien en kun je zien dat ik dat stuk code in mijn "datocms.js" heb geplakt en waar ik de token heb ingesteld.

<img width="700" alt="Screenshot 2023-10-30 at 16 56 30" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/387b83ed-494f-4c7d-aabe-cb8b2f55ba7d">

Hier laat ik zien waar ik mijn token heb opgehaald in mijn headless-cms Dato.

<img width="700" alt="Screenshot 2023-10-30 at 16 58 05" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/e725cd5f-6221-4e02-8091-5d09fd42e2a5">

#### Hulp
Hier had tolga mij geholpen met het maken van een artikel in mijn "Content Delivery API Playground" en een query gekozen (allarticles, title). Dit heb ik later ook aan Sander verteld.

<img width="700" alt="Screenshot 2023-10-30 at 16 57 19" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/d9726f9c-60c4-49ea-9282-50193bd499b7">

Hier Heb ik mijn data gefetched uit Dato.

<img width="500" alt="Screenshot 2023-10-31 at 10 26 23" src="https://github.com/Marwaxhello/choices-choices-the-tech-stack/assets/112861555/d8a84f79-c5be-4eb1-8865-bc010bc79d07">
