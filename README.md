# app PLUeditor

> **⚠️ Ce projet a été entièrement conçu et codé par une intelligence artificielle** (Claude, Anthropic), à la demande et sous la direction d'un utilisateur non-développeur. Aucune ligne de code n'a été écrite manuellement. Testez soigneusement avec vos propres fichiers avant tout usage en production, et gardez toujours une copie de sauvegarde de vos fichiers `.plu` d'origine.

## À quoi sert ce projet ?

Deux outils web autonomes pour gérer les produits (PLU) d'une balance de pesée **Avery Berkel M-Series** (protocole 9100), sans connexion internet, sans installation et sans droits administrateur — juste un navigateur.

Testé concrètement sur des balances **Avery Berkel série XS**.

| Fichier | Rôle |
|---|---|
| `plu-editor.html` | Éditer le fichier PLU exporté de la balance : modifier, créer, copier, supprimer des produits, avec des modèles réutilisables. |
| `plu-poster-generator.html` | Générer des affiches PDF (listes de produits par catégorie) à partir du même fichier PLU. |

Aucune donnée ne quitte votre ordinateur : tout le traitement se fait localement dans le navigateur, aucun fichier n'est envoyé où que ce soit.

## Prise en main rapide

1. Copiez tout le dossier (les deux fichiers `.html`, éventuellement vos fichiers `.plu`) sur une clé USB ou directement sur le poste de travail.
2. Double-cliquez sur `plu-editor.html` (ou `plu-poster-generator.html`) pour l'ouvrir avec n'importe quel navigateur déjà installé (Chrome, Firefox, Edge...).
3. Récupérez le fichier PLU depuis la balance (voir ci-dessous), puis chargez-le dans l'outil.

Le bouton **"Guide d'utilisation"** dans `plu-editor.html` détaille aussi cette procédure, ainsi que le renvoi du fichier modifié et la marche à suivre en cas d'erreur ou de plantage de la balance.

## Récupérer le fichier PLU depuis la balance (export)

1. Insérez une clé USB **formatée en FAT ou FAT32** dans l'emplacement prévu pour le rouleau de papier.
2. Appuyez sur le bouton **POWER / TRIANGLE** pour ouvrir le menu *Manager*, puis validez avec **ENTRÉE**.
3. Dans le menu de navigation, sélectionnez **6. Sauvegarde USB**.
4. Puis **1. Sauvegarde fichier**.
5. Puis **1. Produits**.
6. Tapez un nom de fichier au clavier et validez avec **ENTRÉE**. Gardez un nom court (8 caractères maximum, sans espace ni accent) : certaines balances refusent les noms trop longs ou trop particuliers.
7. `CHARGEMENT...` s'affiche jusqu'à la fin de l'opération.

Le fichier est alors disponible sur la clé USB, prêt à être ouvert dans `plu-editor.html` ou `plu-poster-generator.html`.

## `plu-editor.html` — Éditeur de produits

- **Tableau de navigation** paginé avec recherche par PLU, libellé ou libellé étiquette.
- **Modifier** un produit existant (le PLU n'est jamais modifiable une fois créé), **Copier** vers un nouveau PLU, ou **Supprimer**.
- **Créer un produit** : PLU automatique (premier libre entre 1 et 999) ou personnalisé, avec avertissement si le PLU choisi existe déjà.
- **Modèles** réutilisables (PVP Market, Charcuterie KG Market, Charcuterie UNITAIRE Market) qui pré-remplissent automatiquement les réglages techniques d'un nouveau produit. Gérables depuis le bouton **"Gérer les modèles"** (renommage, préfixe de code-barre, modification détaillée de chaque valeur) — réglages mémorisés dans le navigateur, ou exportables de façon permanente via **"Télécharger cette page avec ces modèles"**.
- Champs obligatoires (sauf textes libres), prix acceptant virgule ou point, accents/guillemets automatiquement neutralisés (compatibilité balance), retours à la ligne convertis proprement.
- Export du fichier modifié en conservant strictement la structure XML d'origine (en-tête, encodage, sections non éditées).

## `plu-poster-generator.html` — Générateur d'affiches PDF

- Importez le même type de fichier PLU.
- Créez des **catégories** libres (réordonnables).
- Affectez chaque produit à une catégorie via des boutons radio ("Ne pas inclure" par défaut).
- Filtrez les produits à 0,00 € de la sélection.
- **Renommez** un produit pour l'affiche uniquement (sans toucher au fichier .plu d'origine).
- **Téléchargez le PDF** (format A4, un tableau Nom/PLU par catégorie, jamais deux catégories sur une même page) via l'impression du navigateur.
- **Sauvegardez/rechargez votre sélection** (catégories, affectations, renommages) dans un fichier `.json` séparé, pour reprendre le travail plus tard.

## Fichiers d'exemple

`COUCOU - Copie.plu` et `NUL - Copie.plu` sont des exports réels utilisés pour développer et tester ces outils — utiles pour se familiariser avec l'interface avant de charger vos propres fichiers.

## Limites connues

- Les modèles enregistrés via "Gérer les modèles" sont propres au navigateur utilisé (stockage local) ; utilisez "Télécharger cette page avec ces modèles" pour les rendre permanents et portables.
- Le nom de fichier accepté par la balance à l'import peut être limité (souvent 8 caractères, sans espace ni accent) — `plu-editor.html` propose et vérifie automatiquement un nom compatible.
- Aucune bibliothèque externe, aucune connexion réseau requise : tout fonctionne en local, y compris la génération PDF (via l'impression du navigateur).
