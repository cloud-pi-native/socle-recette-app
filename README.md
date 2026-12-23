# Application stateless de recette Socle

L’image sert une page statique sur `/`, et un marqueur sur `/marqueur.txt`.
Elle n’a pas de base de données. Le chart remplace le marqueur par un fichier
issu d’une ConfigMap ; un changement de valeur redémarre le déploiement.

- `REC-04` : déployer le chart au chemin `helm` du dépôt qui contient également
  le code applicatif. Attendu : `rec-04-helm` sur `/marqueur.txt`.
- `REC-05` : les tags Git `rec-05-r1`, `rec-05-r2` et `rec-05-r3`
  sélectionnent trois révisions du chart, avec le même chemin de values
  `helm/values-rec-05.yaml`. Garder la même image par digest dans les trois
  stages et relever le SHA correspondant à chaque tag.
- `REC-06` : utiliser `helm/values-rec-06-base.yaml` et le fichier de values
  externe de `socle-recette-infra`. Vérifier le résultat en inversant l’ordre.

Pour le rendu ou le déploiement, fournir `image.repository` et `image.digest`
via un fichier de values de campagne. Ne pas le renseigner avec une image ou
un accès de production. Le chart crée un Service interne uniquement :
convenir d’un accès de vérification autorisé au service sur MI avant l’essai.

## Publication de l’image

Depuis GitHub Actions, lancer **Publier l’image de recette** sur `main`.
Le workflow publie sur GHCR une image `linux/amd64` et `linux/arm64` sous un
même index OCI. Le tag identifie le SHA du commit construit. Récupérer le
lien par digest dans le résumé du workflow, puis vérifier l’accès depuis
la cible de recette avant de renseigner les values.
