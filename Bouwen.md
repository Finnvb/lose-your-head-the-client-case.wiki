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

createClient wordt geïmporteerd. De data van de custom type ```story``` wordt ingeladen en gestopt in een variabele document. Als document bestaat, wordt het teruggegeven, zo niet krijg je een error.
```
import createClient from '$lib/prismicClient'

export async function load({ fetch, request }) {
	const client = createClient({ fetch, request });
	const document = await client.getAllByType('story');

//   console.log(document);

	if (document) {
		return { document };
	}

	error(404, 'Not found');
}
```


Voor animaties heb ik een pageTransition component gemaakt. Svelte heeft zelf animaties waar je gebruik van kunt maken. In de script tag importeer ik de fly animatie.
```
<script>
	import { fly } from 'svelte/transition';
	export let pathname = '';
</script>

{#key pathname}
	<div in:fly={{ x: -5, duration: 500, delay: 500 }} out:fly={{ x: 5, duration: 500 }}>
		<slot />
	</div>
{/key}
```


In de +layout.svelte bestand maak ik gebruik van dit component. Ik omwikkel ```<slot></slot>``` met de pageTransition component waardoor elke pagina een korte fly-in animatie krijgt.
```
<script>
import PageTransition from '$lib/components/PageTransition.svelte';

/** @type {import('./$types').LayoutData} */
export let data;
    import '../styles/global.css'

</script>


<PageTransition pathname={data.pathname}>
<slot></slot>

</PageTransition>
```