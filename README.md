# Minugrippe

Minuteur de prise de médicaments : deux gros boutons, **Paracétamol** et **Ibuprofène**, et un compte à rebours de 6 heures pour chacun.

**Utiliser l'application : <https://jeanned4rk.github.io/Minugrippe/>**

## Fonctionnement

- Un appui sur un bouton enregistre la prise et lance un compte à rebours de 6 h, indépendant pour chaque médicament.
- Un appui avant la fin enregistre une nouvelle prise et relance le compte à rebours.
- Une fois le délai écoulé, « Prise autorisée » s'affiche en vert.
- « Annuler la dernière prise » corrige un appui accidentel.

## Données

- L'application ne collecte et n'envoie aucune donnée : ni compte, ni cookie, ni outil de mesure d'audience.
- Les prises (20 dernières par médicament) sont stockées dans le `localStorage` du navigateur.
- Une session n'est pas transférable vers un autre navigateur ou appareil.
- Effacer les données du site, ou utiliser la navigation privée, fait perdre l'historique.

Comme tout hébergeur, GitHub Pages peut journaliser les adresses IP des visiteurs. Les prises, elles, ne quittent jamais le navigateur.

## Avertissement

Minugrippe n'est pas un dispositif médical. L'application vérifie uniquement un délai de 6 h : elle ne contrôle ni la dose maximale par jour, ni les contre-indications, ni les interactions. Suivez la notice et l'avis de votre médecin ou pharmacien.

## Héberger soi-même

Toute l'application tient dans `index.html`, sans dépendance ni étape de build. Ouvrez le fichier dans un navigateur, ou servez-le avec Docker :

```sh
docker compose up -d
```

L'application est alors disponible sur <http://localhost:8085>.

Le délai se règle avec la constante `DELAY` dans `index.html`.
