Les API I/O sont un ensemble d'outils permettant d'effectuer diverses action dans plusieurs domaines. Les API sont gérée par un coeur qui va dispatcher vos requêtes et vous fournir en retour les données souhaitées au format JSON/XML

D'autres formats peuvent êtres pris en charge si vous m'en faite la demande.

### Liste des API

| Nom de l'API  | Description                                                  | Auth | Cache |
| :------------- |:------------------------------------------------------------|:-----:|:----:|
| Buddy | _Permet de récupérer votre liste d'amis DVP pour l'utiliser dans votre application_ | Chat | 30 min |
| Cloud | _Permet de sauvegarder des données liées à un utilisateur et de les récupérer par la suite_ | Chat | - |
| Feed | _Permet de récupérer les dernières actualité et/ou votre flux d'activité personnel_ | Chat | 5 min |
| Search |  _Permet d'effectuer des recherches sur différents sites_ | - | - |
| Smileys | _Retourne la liste complète des smileys disponibles sur le FTP des médias_ | - | 24h |
| Alias | _Permet de stocker des paires clé/valeur liée à un utilisateur_ | Chat | - |

### S'authentifier sur une API

Pour vous authentifier il suffit de renvoyer le token de l'utilisateur, une fois fait l'API vous fournira les données liée à l'utilisateur si sa session est valide.

Pour le chat il s'agit de la variable `session` qui se trouve dans le scope principal.

### Données reçues

**Les API ne vous transmettent jamais de données personnelles**, vous ne connaîtrez pas non plus l'ID ou le pseudo du membre. Les données sont mises en cache pour une durée prédéterminée pour chaque API

Toutes les données sont formatées de la même manière, vous avez trois objets déterminant l'état de votre requête:

| Etat | Description | Sample |
|:----:|:-----------|:----------|
|Success| Cet état est retourné quand aucune données ne sont renvoyées et que la requête s'est exécutée correctement | ``` {success:{'id':'','msg':''}} ``` |
|Error| Cet état est retourné quand une erreur surviens | ``` {error:{'id':'','msg':''}} ``` |
|Data| Cet état est retourné quand la requête s'est executée correctement et que des données sont disponibles | ``` {data:{}} ``` |

