<p align="center">
  <img src="images/icone.png" width="96" alt="Icône LiveWard">
</p>

<h1 align="center">LiveWard</h1>

<p align="center">
  Le score des matchs LoL Esports en direct, par-dessus n'importe quelle appli Android.
</p>

<p align="center">
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Version 7.3" src="https://img.shields.io/badge/version-7.3-informational">
</p>

---

Je regarde les matchs de League of Legends sur le téléphone, souvent avec une autre appli ouverte. LiveWard affiche le score en direct dans une **bulle flottante** au-dessus de tout le reste, se lance tout seul avant les matchs que je suis, et passe en **Live Update** dans la barre d'état sur Android 16 et plus.

<p align="center">
  <img src="images/06-bulle.png" width="360" alt="Bulle flottante : LOS 1–1 Team Liquid, game 3, 6–2 aux kills, 27:12">
</p>

## Captures

| Accueil | Match | Panneau de la bulle | Compétition |
|:---:|:---:|:---:|:---:|
| <img src="images/01-accueil.png" width="200" alt="Accueil : deux matchs en direct"> | <img src="images/02-match.png" width="200" alt="Fiche d'un match terminé : score, games, statistiques"> | <img src="images/03-panneau-bulle.png" width="200" alt="Panneau de détail ouvert depuis la bulle"> | <img src="images/05-systeme-suisse.png" width="200" alt="Mondial : bilans du système suisse"> |

<p align="center">
  <img src="images/04-live-update.png" width="520" alt="Live Update dans le volet de notifications : série 1–1, kills 6–2, 26 min">
</p>

## Fonctionnalités

- **Bulle flottante** au-dessus des autres applis (stream, réseaux sociaux…) : score de la série, kills et durée de la game en cours, couleurs des deux équipes. Un appui ouvre un panneau de détail (or, tours, onglets si plusieurs matchs sont en cours).
- **Suivi automatique** : on choisit ses ligues et ses équipes, LiveWard programme des alarmes et démarre le suivi juste avant le match, même téléphone verrouillé.
- **Live Update et Now Bar** (Android 16+) : le score dans la barre d'état et sur l'écran verrouillé, sans ouvrir l'appli.
- **Timeline** des matchs en direct, à venir et terminés.
- **Fiches match, équipe et joueur** : games, statistiques, courbe d'or, effectifs, confrontations directes.
- **Compétitions** : classements, arbres de tournoi, système suisse des Mondiaux.
- Interface en français, police agrandie prise en charge, portrait et paysage.

## Sous le capot

| | |
|---|---|
| Langage et UI | Kotlin, Jetpack Compose, y compris pour la bulle (Compose dans une fenêtre en overlay) |
| Arrière-plan | Service de premier plan, alarmes exactes, WorkManager pour la synchro du calendrier, reprise après redémarrage et changement d'heure |
| Données | API publique lolesports, OkHttp, kotlinx.serialization avec des modèles tolérants aux changements d'API, cache local, DataStore pour les réglages |
| Robustesse | Configuration distante avec coupe-circuit, journal d'erreurs circulaire, logique de suivi isolée en fonctions pures |
| Qualité | Tests JVM sur de vraies réponses de l'API, lint bloquant, Baseline Profile pour le démarrage |
| Outillage | Mode démo qui rejoue une vraie game, scènes de rendu pour chaque état de la bulle, génération Python de la table des couleurs d'équipe |

Pas de framework d'injection de dépendances ni de bibliothèque superflue : l'APK release pèse moins de 3 Mo.

## Historique

Une vingtaine de versions livrées en octobre 2026, pendant les Mondiaux :

| Version | Contenu |
|---|---|
| 1 | Bulle de score live |
| 2 – 3 | Historique, pages équipe, compétitions dans l'appli (classements, arbres) |
| 4 | Chrono, courbe d'or, bulle en pilule |
| 5 | Fiabilité du suivi en arrière-plan, après un audit complet |
| 6 | Refonte graphique et nouvelle identité visuelle |
| 7 | Compatibilité : téléphones sans Live Update (testé sur Android 10), Android 17, performances |

## Installer

L'APK signé est dans les [Releases](../../releases). Android 8.0 minimum.

1. Télécharger `liveward-v7.3-release.apk` sur le téléphone et l'ouvrir (autoriser l'installation depuis cette source).
2. Au premier lancement, l'appli guide vers les autorisations : affichage par-dessus les autres applis et notifications (obligatoires), alarmes exactes et exemption d'optimisation de batterie (recommandées).
3. Sur Samsung, mettre LiveWard dans « Applis jamais en veille » pour que les alarmes ne soient pas coupées.

## Code source

Le code est dans un dépôt privé. Je le montre volontiers sur demande.

---

<sub>LiveWard n'est pas approuvé par Riot Games et ne reflète pas les opinions de Riot Games ni de quiconque participe officiellement à la production ou à la gestion des propriétés de Riot Games. Riot Games et toutes les propriétés associées sont des marques commerciales ou des marques déposées de Riot Games, Inc. Les logos d'équipes appartiennent à leurs détenteurs respectifs.</sub>
