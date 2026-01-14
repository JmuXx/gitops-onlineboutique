# Statut Argo CD : "Progressing" sur un cluster local kind

## Contexte
Ce projet met en œuvre une approche **GitOps** pour déployer l’application **Google Online Boutique** à l’aide de :
- Argo CD
- Kustomize
- Kubernetes (cluster local **kind**)

Deux environnements sont gérés :
- `onlineboutique-dev`
- `onlineboutique-prod`

Dans l’interface Argo CD, les applications apparaissent comme **Synced** mais restent en état **Progressing**.

![Statut Progressing dans Argo CD](./screenshots/processing.png)

## Comportement observé

- Tous les pods Kubernetes sont en état **Running**
- Les services sont correctement créés
- Le statut Argo CD reste **Progressing**
- Le site e-commerce est accessible en local via le port-forward

![Site E-commerce Accessible en local](./screenshots/website.png)


