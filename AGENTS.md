# STI3D

## Développement et validation

- Partir de la dernière version de main, utiliser une branche codex/<sujet> par objectif et ouvrir une pull request. Ne pas écraser l’historique.
- Identifier le comportement attendu et reproduire le défaut. Ajouter un cas de régression si le comportement n’est pas couvert. Relancer les contrôles concernés après une correction.
- Indiquer dans la demande de fusion les commandes exécutées, les résultats et les contrôles restant à faire. Vérifier les résultats GitHub Actions du dernier commit avant de fusionner.
- Pour une livraison Sites, relever la version et le commit source, comparer les fichiers concernés et vérifier le déploiement. Conserver les règles GitHub lors des imports. Une compilation réussie ne confirme pas une mise en ligne.
- Utiliser des exemples fictifs. Ne jamais intégrer de jetons, de données personnelles ou de fichiers de configuration locaux.

### Vérifications du projet

- Exécuter `python3 -m unittest discover -s bridge`, `python3 -m unittest discover -s scripts -p 'test_supply_prices.py'`, `npm ci`, `npm test` et `npm run build` avec un catalogue vide.
- Pour les changements du collecteur PC et des médias, vérifier aussi les tests Python sous pc et tests avec les dépendances locales. Décrire séparément les contrôles sur matériel réel.
- Ne pas déclencher d’impression, modifier un profil utilisateur ou contacter une imprimante pendant les tests automatisés.
