> [!WARNING]
> **⚠️ ARCHIVED:** This repository is no longer maintained. The project has moved to [smals-belgium/shared-myhealth](https://github.com/smals-belgium/shared-myhealth/tree/main/packages/web-component-integration).
> The up-to-date version of this page is at: https://github.com/smals-belgium/shared-myhealth/blob/main/packages/web-component-integration/guidelines/21-regional_differences.md

# Handling regional differences

Unfortunately we all know that not all regions make their data available the same way, or even at all. The latter case
specifically requires our attention when developing web components that can be used in a federal context.

## What to do when some regions don't provide data for a web component ?

NIHDI requires us to display a very specific message in this case.  
Here are the translations for all 3 national languages and English:

### English

> There's no data available.  
> If you are looking for data from your healthcare professional or hospital in Flanders, it's possible that no data 
has been registered for you.  
> If you are looking for data from your healthcare professional or hospital in Brussels 
or Wallonia, we are not able to show the data in this application.  
> Please check if your data is available through the GP.

### German

> Keine Daten verfügbar.  
> Wenn Sie nach Informationen von Ihrem Gesundheitsdienstleister oder Krankenhaus in Flandern suchen, ist es möglich,
dass keine Daten für Sie registriert wurden.  
> Wenn Sie nach Informationen von Ihrem Gesundheitsdienstleister oder Krankenhaus in Brüssel oder Wallonien suchen,
können diese Daten in dieser Anwendung derzeit nicht angezeigt werden.  
> Bitte überprüfen Sie, ob Ihre Daten über den Hausarzt.

### French

> Aucune donnée disponible.  
> Si vous recherchez des données provenant de votre professionnel de santé ou de votre hôpital en Flandre, il est 
possible qu’aucune donnée n’ait été enregistrée pour vous.  
> Si vous recherchez des données provenant de votre professionnel de santé ou de votre hôpital en Bruxelles ou de la
Wallonie, cette application ne peut actuellement pas afficher ces données.  
> Veuillez vérifier si vos données sont disponibles par l'intermédiaire du médecin.

### Dutch

> Er zijn geen gegevens beschikbaar.  
> Als je op zoek bent naar gegevens van je zorgverlener of ziekenhuis in Vlaanderen, is het mogelijk dat er geen
gegevens voor jou geregistreerd zijn.  
> Als je op zoek bent naar gegevens van je zorgverlener of ziekenhuis in Brussel of Wallonië, we kunnen deze gegevens 
niet tonen in deze applicatie.  
> Controleer of je gegevens beschikbaar zijn via de huisarts.

