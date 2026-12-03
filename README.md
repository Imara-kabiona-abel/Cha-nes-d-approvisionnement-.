# TraceMed v2 — registre de stock vérifiable, ancré sur Cardano Preprod

Prototype de recherche (concours Cardano Impact DRC, piste médicaments et intrants de santé). Il illustre une hypothèse ; il ne prouve pas qu'une blockchain est la bonne réponse. **Réseau de test uniquement. Aucune donnée réelle.**

## Fichiers à mettre dans le dépôt GitHub
`index.html`, `sw.js`, `README.md` (à la racine). Puis Settings → Pages → `main` / `(root)`.

## Audit de la v1 : failles trouvées et corrections

| # | Faille (v1) | Gravité | Correction (v2) |
|---|---|---|---|
| 1 | **XSS à l'import** : l'import JSON acceptait n'importe quel champ, et l'empreinte, le numéro et la quantité étaient insérés sans échappement dans la page. Un fichier piégé pouvait exécuter du code. | Haute | Validation stricte de chaque ligne (types, longueurs, formats, 64 caractères hexadécimaux), import refusé en bloc si une ligne est invalide, échappement de toutes les valeurs affichées. |
| 2 | **La chaîne rassurait à tort** : « Chaîne intacte » ne détecte ni la suppression des dernières lignes, ni une réécriture complète avec recalcul des empreintes (aucune clé secrète). | Haute | Message honnête, et **contrôle contre une ancre** : les lignes ancrées doivent toutes rester présentes et inchangées ; suppressions et modifications sont détectées, les ajouts postérieurs sont acceptés. |
| 3 | **Comparaison d'ancre trop grossière** : toute nouvelle ligne rendait la racine « différente ». | Moyenne | Chaque ancre conserve la liste de ses feuilles ; le contrôle distingue altération et ajout. |
| 4 | **Racine de Merkle ambiguë** : pas de séparation feuille/nœud, nœud impair dupliqué (même racine pour des listes différentes). | Moyenne | Préfixes `leaf|` et `node|`, nœud impair remonté tel quel, nombre de lignes inclus dans les métadonnées. |
| 5 | **Import fusionné sans contrôle** : des lignes d'un autre appareil pouvaient forker ou casser la chaîne. | Moyenne | Fusion, puis vérification complète de toutes les chaînes ; si une anomalie apparaît, rien n'est modifié. |
| 6 | **Quantités décimales ou négatives** acceptées, empreintes dépendantes du format numérique. | Moyenne | Entiers uniquement, signe contrôlé selon le type, bornes. |
| 7 | **Stock fragmenté** par la casse et les espaces (« SRO » ≠ « sro »), dates de péremption incohérentes non signalées, sorties supérieures au stock sans avertissement. | Moyenne | Clés normalisées, alerte de dates incohérentes, confirmation avant une sortie qui rend le stock négatif. |
| 8 | **« Hors ligne » non tenu** : la page ne se rouvrait pas sans réseau. | Moyenne | `sw.js` (cache après la première visite). |
| 9 | **Horodatage de l'horloge locale** présenté sans réserve. | Faible | Mention explicite : seule la date de la transaction d'ancrage fait foi. |
| 10 | **Effacement sans garde-fou**, données fictives mélangées à un registre existant. | Faible | Avertissements, export recommandé avant effacement. |

Limites restantes, volontairement non résolues : la vérité de la saisie, l'horloge locale entre deux ancrages, le chiffrement du stockage local, la gouvernance des clés.

## Intégration Cardano (onglet « Intégrité & Cardano »)
Flux : portefeuille CIP-30 → transaction de test sur **Preprod** avec la racine de Merkle dans les métadonnées (label 674, `msg`) → enregistrement de l'ancre et de ses feuilles → vérification sur la chaîne via Blockfrost.

Protections intégrées : refus d'un portefeuille sur le réseau principal (`getNetworkId` doit valoir 0), réseau « Preprod » imposé à la bibliothèque, clé Blockfrost gardée en `sessionStorage` seulement, ancrage refusé si la chaîne locale est rompue, confirmation avant signature, la bibliothèque n'est chargée qu'au clic.

### Mise en route
1. Installez un portefeuille compatible CIP-30 (Lace, Eternl, etc.), passez-le sur **Preprod**, obtenez des ADA de test auprès du robinet officiel (documentation Cardano, rubrique testnets).
2. Créez un compte gratuit Blockfrost, un projet **Cardano Preprod**, et copiez sa clé.
3. Ouvrez le site, chargez des données fictives, onglet « Intégrité & Cardano » : choisissez le portefeuille, collez la clé, « Connecter », « Ancrer ». Signez dans le portefeuille.
4. Après environ une minute : « Vérifier sur la chaîne ». Puis ajoutez des lignes, supprimez-en une, et utilisez « Contrôler le registre ».

### Mode manuel
« Préparer l'ancre » affiche les métadonnées ; envoyez-les avec `cardano-cli` (adaptez à votre version : `cardano-cli conway transaction build --help`), puis collez le hash de la transaction pour l'enregistrer :
```
cardano-cli conway transaction build --testnet-magic 1 --tx-in <TXHASH#INDEX> \
  --change-address <ADRESSE_TEST> --metadata-json-file metadata.json --out-file tx.raw
cardano-cli conway transaction sign --tx-body-file tx.raw --signing-key-file payment.skey \
  --testnet-magic 1 --out-file tx.signed
cardano-cli conway transaction submit --tx-file tx.signed --testnet-magic 1
```

## Ce qui a été testé, et ce qui ne l'a pas été
- **Testé automatiquement :** SHA-256 contre des valeurs de référence, chaîne, détection de falsification et de suppression par l'ancre, rejet d'un import piégé, refus d'un portefeuille mainnet, déroulement complet de l'ancrage et de la vérification **avec un portefeuille, une bibliothèque Lucid et un Blockfrost simulés**.
- **Non testé :** l'appel réel à Lucid, à Blockfrost et à un vrai portefeuille. La version `lucid-cardano@0.10.7` chargée depuis unpkg, l'accès navigateur à Blockfrost et le comportement de votre portefeuille sont à valider chez vous sur Preprod avant toute présentation. Pour un usage durable, hébergez la bibliothèque vous-même plutôt que de dépendre d'un CDN.

## Dans l'article
Présentez ce code comme une illustration des questions 4 et 5 (coût, saisie, vérification), pas comme une preuve de pertinence. Déclarez l'usage d'un outil d'IA : « Le prototype a été rédigé avec l'aide d'un outil d'IA ; la conception, les tests et les conclusions relèvent de l'équipe. »
