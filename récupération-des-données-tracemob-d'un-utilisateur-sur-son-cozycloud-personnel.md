Dans le cadre du projet Agremob à la Rochelle, l'expérimentation self data permet aux utilisateurs de gérer leurs données de mobilité personnel avec son espace de données personnel cozycloud. Un cozycloud personnel sera créé pour chaque bêta-testeur.   
Egalement, chaque utilisateur de l'application tracemob qui ne participe pas aux tests Agremob peut se créer un compte cozycloud personnel (c'est gratuit) et relier son compte cozy avec tracemob.   
Les données de traces recueillies par l'application tracemob et traitées par le serveur tracemob seront envoyées sur le cozycloud de l'utilisateur. (et uniquement sur son compte personnel, bien sûr, l'utilisateur garde le plein contrôle sur ses données).    

Chaque nuit, le cozycloud interroge le serveur tracemob pour chaque utilisateur qui a connecté ses données tracemob à son compte cozy. Le déroulé est le suivant :
- Récupération des métadonnées de trips via l'API "datastreams/find_entries/timestamp", sur la key : "analysis/cleaned_trip".
- Pour chaque date de trip récupéré, on requête les données de l'API "timeline/getTrips/<date>"
- Enfin, on récupère les données manuelles via l'API "datastreams/find_entries/timestamp", avec key: "manual/purpose_confirm" + "manual/mode_confirm"

Chaque trip est stocké dans un document JSON, formalisé via un doctype Cozy GeoJSON : https://github.com/cozy/cozy-doctypes/blob/master/docs/io.cozy.timeseries.md
Il est possible de récupérer les données JSON 

Les requêtes effectuées sont disponibles ici : https://github.com/konnectors/tracemob/blob/master/src/trace-requests.js
(le connecteur tracemob est une appli installée sur le cozycloud personnel de l'utilisateur et qui permet aussi de visualiser les derniers déplacements).

En cas de suppression du compte/token tracemob :
- l'utilisateur cozy dont le cozy est connecté au compte tracemob va recevoir un mail pour lui indiquer qu'il y a eu un échec de récupération des données
- ensuite, après un échec de login, on suspend immédiatement la récupération des données, et on ne réessaie pas derrière. Ce n'est débloqué qu'après une reconnexion manuelle de l'utilisateur. ça veut dire que le jour où le serveur tracemob est HS, il faudra au besoin relancer manuellement la récup pour le lendemain côté serveur cozy.
- ensuite la récup des données va encore échouer les 2 jours suivants (puisque le token n'existe plus), mais l'utilisateur cozy ne reçoit pas de mail supplémentaire ; après 3 échecs, cozy arrête les essais de récup des données ; l'utilisateur peut éventuellement rebrancher son cozy sur un autre token tracemob s'il a réinstallé l'appli (ce que j'ai fait), ça rajoutera les nouvelles données à la suite (ce que j'ai constaté).

Non, car la récupération est suspendue uniquement en cas d'échec de login (mauvais identifiant, ou compte supprimé). On évite ainsi des tentatives de connexions inutiles qui pourraient bloquer le compte pour certains connecteurs (typiquement bancaires).
Par contre, si le serveur tracemob est HS, ce sera un autre type d'erreur, et dans ces cas là, on ne suspens pas, la récupération se fera bien automatiquement le lendemain, si le serveur est rétabli. C'est un cas qu'on rencontre régulièrement lors des opérations de maintenance, et qu'on gère donc assez bien.


**Quelques liens utiles**
Reprenez le contrôle de vos données avec Cozy   
Créer un Cozy : https://manager.cozycloud.cc/cozy/create   
Vous connecter à votre Cozy : https://manager.cozycloud.cc/cozy/login    
Guide de prise en main de votre Cozy : https://support.cozy.io/category/49-guide-de-prise-en-main
5304f9ee-7f20-48dd-8d58-9508682597c7