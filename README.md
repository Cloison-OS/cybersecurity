# cybersecurity

Validation de sécurité de **CloisonOS** : batteries de tests reconnues contre l'API et l'interface web d'une appliance, avec leurs scénarios, leurs configurations et leurs résultats **publiés**, en preuve supplémentaire de fiabilité.

- **Phase** : tâche future, après la spécification OpenAPI de l'API ([cloisonos#45](https://github.com/Cloison-OS/cloisonos/issues/45)) et la validation stricte du JSON ([ADR-0041](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0041-strict-json-validation.md)).
- **Outils retenus** :
  - **Schemathesis** : requêtes générées à partir de la spécification OpenAPI, conformité des réponses, codes, erreurs RFC 9457 ;
  - **OWASP ZAP** : analyse de sécurité de l'API et de l'interface web (en-têtes, CSP, cookies, CSRF, injections) ;
  - **k6** : charge et stress (débit, latence, limites de débit, tenue sous rafales, retour à la normale).
- **Environnement** : une VM dédiée ou la CI, face à une instance neuve de l'image ; outils à versions figées, validés au cas par cas comme dépendances de test, jamais embarqués dans l'image.
- **Publication** : pour chaque version de l'image, la version, les commits de chaque dépôt, les versions des outils, les résultats bruts et un résumé.
- **Distinct** de [compliance](https://github.com/Cloison-OS/compliance) (conformité aux référentiels) et de l'outil d'attaque maison du banc (`bin/attaque-api`, [lab#19](https://github.com/Cloison-OS/lab/issues/19)), qu'il complète.

Le dépôt pourra accueillir d'autres familles de tests de sécurité.

## État

Dépôt initialisé ; pas encore de scénario.

## Licence

[BSD-2-Clause](LICENSE).
