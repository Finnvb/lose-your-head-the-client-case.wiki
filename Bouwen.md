Voor dit project heb ik gebruik gemaakt van Sveltekit en prismic.io.

## Sveltekit
Sveltekit is een op componenten gebaseerd Javascript framework. Met Sveltekit kun je web applicaties bouwen. Navigeren door pagina's voelt zeer snel omdat de homepagina aanvankelijk serverside wordt gefetcht maar de rest van de pagina's clientside worden gefetcht waardoor het instant voelt. Als je Sveltekit vergelijkt met andere frameworks is Sveltekit gemakkelijker om in te stappen en te leren. Omdat het een redelijk nieuwe framework is, is het nog steeds in beta. Als er een nieuwere versie van Sveltekit uitkomt kan dit voor problemen zorgen met de huidige versie die ik heb gebruikt.

## Prismic.io
Prismic is een Headless CMS. Het is een CMS backend voor je websites en webapps. Het is geoptimaliseerd om de productiviteit van developers te bevorderen  om pagina's te modelleren met ingevulde content. Het is Api-gebaseerd en te gebruiken met verschillende frameworks. Ik heb zelf een prismic repository opgezet, twee custom types(overview en story) aangemaakt en deze gevuld met de data(titels, content, images) die we hebben gekregen van de opdrachtgever.

## Code voorbeelden


Hieronder wordt in prismicClient.js de verbinding met de juiste repo uit prismic gemaakt.

```
import * as prismic from '@prismicio/client'



const repositoryName = 'ilojobarfvb'

const createClient = (params) => {
  const client = prismic.createClient(repositoryName, params)
  return client
}

export default createClient
```