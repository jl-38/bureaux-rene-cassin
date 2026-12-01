# Bureaux René Cassin — site statique (Hugo)

Site statique du lieu https://www.location-bureau-saint-egreve.fr/, généré avec [Hugo](https://gohugo.io/) et déployé sur GitHub Pages, domaine pointé depuis OVH.

## Développement local

```bash
hugo server -D
```
Ouvre http://localhost:1313/

## Build de production

```bash
hugo --minify
```
Le site généré est dans `public/` (non versionné).

## Déploiement

Le workflow `.github/workflows/hugo.yml` construit et publie automatiquement le site sur GitHub Pages à chaque push sur `main`. **Pas encore poussé sur GitHub** (jeton initial sans scope `workflow`) : une fois un jeton avec ce scope disponible, `git add .github && git commit -m "Ajout du workflow GitHub Pages" && git push`.

Côté GitHub (une fois le dépôt créé) :
1. Settings → Pages → Source : "GitHub Actions".
2. Settings → Pages → Custom domain : `www.location-bureau-saint-egreve.fr` (fichier `static/CNAME` déjà présent).

Côté OVH (zone DNS du domaine) :
1. Ajouter un enregistrement **CNAME** : `www` → `<compte-github>.github.io.`
2. Pour l'apex (`location-bureau-saint-egreve.fr` sans www) : ajouter les enregistrements **A** vers les IP GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153), puis une redirection de l'apex vers `www`.
3. Patienter la propagation DNS (jusqu'à 24 h), puis activer "Enforce HTTPS" dans Settings → Pages.

## Formulaires

Les formulaires de demande de visite et de réservation utilisent [FormSubmit](https://formsubmit.co/) sans backend, vers l'adresse e-mail interne configurée dans `hugo.toml` (`params.formEndpoint`). **La première soumission déclenche un e-mail de confirmation à cette adresse : il doit être validé avant que les demandes suivantes soient transmises.**

## Contenus à confirmer avant mise en ligne publique

- `content/mentions-legales.md` et `content/confidentialite.md` : identité légale de l'éditeur, hébergeur, traitement des données — non publiables en l'état.
- Conditions précises de location du bureau (durée, préavis, dépôt).
