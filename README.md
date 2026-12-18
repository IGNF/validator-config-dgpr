# validator-config-dgpr

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Site](https://github.com/IGNF/validator-config-dgpr/actions/workflows/pages.yml/badge.svg)](https://ignf.github.io/validator-config-dgpr/)

Configuration de [IGNF/validator](https://github.com/IGNF/validator) pour la validation des standards DGPR au niveau du [Validateur](https://demo-validator.ign.fr).

---

## Consulter les modèles

Un démonstrateur interactif est disponible pour parcourir l'ensemble des modèles :
**[validator-config-dgpr](https://ignf.github.io/validator-config-dgpr/)**

---

## Utiliser les modèles

URL du modèle (Utilisé par l'[API de validation](https://demo-validator.ign.fr) : 

> https://ignf.github.io/validator-config-dgpr/config/<modèle>/files.json 


Exemple d'utilisation en ligne de commande (CLI) :

```bash
  java -jar validator-cli.jar document_validator \
    --model https://ignf.github.io/validator-config-dgpr/config/DREAL_canalTMD_2025/files.json \
    --input <dossier_du_document> ...
```

---

## Options de validation par défaut

Le modèle `directive_inondation_2019` déclare dans la propriété `defaultOptions` de son `files.json` les seuils de complexité des géométries (`complexity-tolerance`, mêmes valeurs que gpu-site : `[[-1, 500, 500, 0.1, 50000], [200000, 1000, 1000, 10, 50000]]`). Le validateur ([validator-cli](https://github.com/IGNF/validator) ≥ 4.7.5) les applique quand l'option n'est pas donnée en ligne de commande, qui reste prioritaire. Ils déclarent aussi l'encodage `LATIN1` (`encoding`), le plugin `DGPR` (`plugins`), la tolérance et la simplification (`dgpr-tolerance` 10, `dgpr-simplify` 2), pris en compte par une version du validateur qui lit cette option, `--plugins` en ligne de commande le remplaçant. Les contrôles d'inclusion entre scénarios et de topologie du graphe sont exécutés : le modèle ne déclare ni `dgpr-skip-inclusion` ni `dgpr-skip-graph-topology`. Un validateur plus ancien ignore `defaultOptions`.

---

## Organisation du dépôt

```
config/
├── variables.json           # Variables d'affichage des regex (<MAILLAGE>, <YYYYMMDD>...)
└── <modèle>/
    ├── files.json           # Document (fichiers attendus, contraintes de nommage, métadonnées)
    ├── types/<TABLE>.json   # Colonnes et contraintes de chaque table
    └── codes/               # Tables de codes
```

---

## Modifier les modèles

Les fichiers du dossier config/ ne doivent pas être modifiés à la main. Utilisez l'éditeur dédié : **[IGNF/validator-config-editor](https://github.com/IGNF/validator-config-editor/)**.
