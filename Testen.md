Tijdens de testfase heb ik de website getest op performance. Aangezien niet iedereen in Nigeria een goede internetverbinding heeft is het belangrijk dat de performance goed is.

## HTML Validator

Ik heb de HTML gevalideerd met behulp van HTML Validator. Ik kreeg een warning dat ik een section gebruik zonder h1-h6 element. Oplossing hiervoor is om de section te veranderen naar een div element. Na dit te hebben veranderd ging de warning weg.

![afbeelding](https://user-images.githubusercontent.com/26089533/195083775-a7953ddc-80ab-4a4f-89f1-cc499e902363.png)

## Lighthouse
Ook heb ik Lighthouse gebruikt om de performance van de website te testen.

![afbeelding](https://user-images.githubusercontent.com/26089533/195086308-d73f2b93-6c5a-4946-a3da-e6e8c93b4995.png)

![afbeelding](https://user-images.githubusercontent.com/26089533/195086937-bcd1bbd4-2fe9-4da5-b2c9-c4d79aa88ce1.png)

Er waren een aantal dingen die verbeterd kon worden voor het verbeteren van de performance. Denk hierbij het beter optimaliseren van de images, images een width en height geven, ervoor zorgen dat tekst zichtbaar blijft tijdens het laden van webfonts etc.

Uit de Lighthouse check kwam naar voren dat je de performance vooral kan verbeteren door de images te optimaliseren. Bijvoorbeeld door de images een next-gen format te geven(WebP ipv PNG), elke image een expliciete width en height te geven en de bestandsgroottes te verminderen.

## Responsive

Verder heb ik de website responsive gemaakt zodat het op mobiel er ook goed uitziet. Dit heb ik gedaan door middel van media queries. Als de breedte van het scherm kleiner is dan 40rem wordt de code tussen haakjes uitgevoerd.
 

```
@media (max-width: 40em) {
		div {
			flex-direction: column-reverse;
		}

		h1 {
			font-size: 3rem;
		}

		h2 {
			font-size: 1.2rem;
		}

		div img {
			margin-bottom: 2rem;
			width: 300px;
		}
	}
```

