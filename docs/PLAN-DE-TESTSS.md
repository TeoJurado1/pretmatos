# Plan de tests - PrêtMatos

| Route ou règle | Test unitaire ? | Test d'intégration ? | Commentaire |
|---|---|---|---|
| GET /api/health | Oui | Non | Vérifie le statut et la version |
| GET /api/materiels | Oui | Oui | Liste et disponibilité |
| POST /api/prets | Oui | Oui | Prêt créé (201) |
| PUT /api/prets/:id/retour | Oui | Oui | Retour enregistré (200) |
| Emprunteur vide -> 400 | Oui | Non | Testé seulement en unitaire |
| Matériel déjà prêté -> 409 | Oui | Oui | Bien couvert |
| Prêt déjà rendu -> 409 | Non | Non | Règle non testée |

## Ce qui n'est pas testé

- La règle prêt déjà rendu -> 409.
- La lecture de la version dans la variable APP_VERSION.
- Le comportement de l'API si la base MySQL est indisponible.

## Recette manuelle sur le staging

- `/api/health` répond ok avec la bonne version
- `/api/materiels` renvoie les 6 matériels
- Un prêt répond 201, puis le même prêt répond 409
- Un retour répond 200, puis un second retour répond 409