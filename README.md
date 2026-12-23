# Application stateless de recette Socle

L’image sert une page statique sur `/`, et un marqueur sur `/marqueur.txt`.
Elle n’a pas de base de données. Le chart remplace le marqueur par un fichier
issu d’une ConfigMap ; un changement de valeur redémarre le déploiement.

- `REC-04` : déployer le chart au chemin `helm` du dépôt qui contient également
  le code applicatif. Attendu : `rec-04-helm` sur `/marqueur.txt`.
- `REC-05` : le modèle fournit les valeurs `rec-05-r1`, `rec-05-r2` et
  `rec-05-r3`. Avant la campagne, préparer trois révisions Git distinctes qui
  appliquent respectivement ces valeurs sur le même chemin de values. Garder
  la même image par digest dans les trois stages. Les trois fichiers exemples
  ne sont pas eux-mêmes les trois révisions à publier.
- `REC-06` : utiliser `helm/values-rec-06-base.yaml` et le fichier de values
  externe de `socle-recette-infra`. Vérifier le résultat en inversant l’ordre.

Pour le rendu ou le déploiement, fournir `image.repository` et `image.digest`
via un fichier de values de campagne. Ne pas le renseigner avec une image ou
un accès de production. Le chart crée un Service interne uniquement :
convenir d’un accès de vérification autorisé au service sur MI avant l’essai.
