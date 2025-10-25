# MonChauffagiste.brussels

Site WordPress pour MonChauffagiste.brussels

## Description

Site vitrine pour une entreprise de chauffage à Bruxelles.

## Stack Technique

- WordPress
- Thème custom (ThemeForest)
- Hébergement : OVH
- Déploiement : Git + Webhook automatique

## Déploiement

Le site est automatiquement déployé sur OVH via webhook GitHub lors de chaque push sur la branche `main`.

## Développement Local

```bash
git clone https://github.com/delvauxo/monchauffagiste-wordpress.git
cd monchauffagiste-wordpress
```

## Structure

```
/
├── wp-content/
│   └── themes/
│       └── [theme-custom]/
├── README.md
└── [WordPress core files]
```
