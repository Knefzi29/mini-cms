# Session 14 - Défi

Connexion enregistre le jeton toute seule : oui 
la requête de connexion retourne le jeton en clair dans la réponse JSON, mais c'est au client — Postman, app mobile, script — de le copier/stocker et de le renvoyer dans  ; côté serveur, Laravel enregistre seulement le hash dans Authorization: Bearer ...personal_access_tokens

Créer un article répond 201 sans copier le jeton : non
201 sans jeton valide envoyé dans l'en-tête , la route protégée par  rejette la requête avec  avant la création Authorization: Bearer ...auth:sanctum401 Unauthorized

Le fichier exporté ne contient aucun jeton : oui 
en temps normal, une collection/requête exportée sans jeton saisi en clair n'inclut pas de secret — sauf si vous avez collé le jeton directement dans un champ, un script ou une variable exportée

Le dépôt est public. Que risquez-vous si le fichier exporté contient un jeton, et comment l'annuler ?
N'importe qui peut lire le jeton dans l'historique Git (même après suppression dans un commit ultérieur, l'historique conserve l'ancienne révision) et exécuter des requêtes API au nom de ce compte tant que le jeton reste valide
Pourquoi les écritures de l'API passent-elles par les Form Requests et PostPolicy plutôt que par des règles écrites dans Api\PostController ?
Le contrôleur reste léger et centré sur le flux HTTP (réception, délégation, réponse JSON), tandis que la validation des données vit dans la  et la logique d'autorisation (qui peut créer, modifier ou supprimer un article précis) vit dans .Form RequestPostPolicy