<div align="center">

<img src="assets/wakup-icon.png" alt="Icône WAKUP" width="128" height="128">

# WAKUP

### Réveille-toi. Bouge. Progresse.

**Le réveil qui lance ta séance de sport du matin.**

[![Version](https://img.shields.io/github/v/release/baysiva/wakup-releases?style=for-the-badge&label=version&color=22E4F5)](https://github.com/baysiva/wakup-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-39FF88?style=for-the-badge&logo=android&logoColor=white)](#installation-sur-android)
[![iOS](https://img.shields.io/badge/iOS-bient%C3%B4t-8A94A6?style=for-the-badge&logo=apple&logoColor=white)](#configuration-requise)

[![Hors ligne](https://img.shields.io/badge/hors_ligne-100%25-0B1426?style=flat-square)](#fonctionnalités)
[![Sans matériel](https://img.shields.io/badge/exercices-50_sans_mat%C3%A9riel-0B1426?style=flat-square)](#fonctionnalités)
[![Téléchargements](https://img.shields.io/github/downloads/baysiva/wakup-releases/total?style=flat-square&label=t%C3%A9l%C3%A9chargements&color=22E4F5)](https://github.com/baysiva/wakup-releases/releases)

**[⬇️ Télécharger la dernière version](https://github.com/baysiva/wakup-releases/releases/latest)**

[Présentation](#présentation) •
[Fonctionnalités](#fonctionnalités) •
[Installation](#installation-sur-android) •
[Fiabilité du réveil](#fiabilité-du-réveil) •
[Vérifier le fichier](#vérifier-le-téléchargement) •
[Configuration requise](#configuration-requise) •
[Versions](#historique-des-versions) •
[Santé](#avertissement-santé)

</div>

---

## Présentation

**WAKUP** transforme le réveil du matin en séance de remise en forme personnalisée.

1. **La veille**, tu choisis ton heure de réveil, ton objectif, ton niveau et la durée de ta séance.
2. **Le matin**, l'alarme sonne, même si l'application est fermée ou le téléphone verrouillé. Tu l'arrêtes, éventuellement en résolvant un petit défi.
3. **WAKUP prépare une séance** adaptée à ton profil, à ta forme du jour et à ce que tu as déjà travaillé les jours précédents.
4. **La séance est guidée** : exercice en cours, chronomètre, temps de repos, variantes plus faciles ou plus difficiles.
5. **Tu valides** : la séance est enregistrée, tu gagnes de l'expérience et tu suis ta progression.

> Ce dépôt public contient uniquement les **versions installables** de WAKUP. Le code source est privé.

## Fonctionnalités

| Domaine | Contenu |
| --- | --- |
| ⏰ **Réveil fiable** | Plusieurs alarmes, répétition par jour, son et volume, vibration, rappel (snooze), **défi calcul** pour arrêter l'alarme, test en 10 secondes. Sonne application fermée, écran verrouillé et après un redémarrage |
| 🧍 **Profil sportif** | Objectif (énergie, mobilité, endurance, renforcement, perte de poids), niveau débutant, intermédiaire ou avancé, durée de 3 à 30 minutes, zones à ménager (genoux, poignets, dos, épaules, pas de sauts) |
| 🏋️ **Bibliothèque** | 50 exercices sans matériel avec groupe musculaire, difficulté, variantes facile et difficile, et animation de démonstration |
| 🧠 **Programme du jour** | Séance composée par règles selon le niveau, l'objectif, la durée, la fatigue déclarée, les limitations et la récupération musculaire |
| ⏱️ **Séance guidée** | Compte à rebours, timer, repos, pause, vibrations, écran maintenu allumé |
| 📈 **Suivi** | Historique, minutes d'activité, exercices réalisés, séries de jours consécutifs, graphiques hebdomadaires et mensuels |
| 🏅 **Motivation** | Expérience, niveaux, 10 badges, conseils du coach, ajustement du niveau selon ton ressenti |
| 📴 **Hors ligne** | Tout fonctionne sans réseau. Aucun compte n'est nécessaire |

## Installation sur Android

1. Ouvre la [dernière version](https://github.com/baysiva/wakup-releases/releases/latest) depuis ton téléphone.
2. Dans **Assets**, touche le fichier `wakup-<version>.apk` pour le télécharger.
3. Ouvre le fichier téléchargé. Si Android le demande, autorise ton navigateur ou ton gestionnaire de fichiers à **installer des applications inconnues**.
4. Si Play Protect affiche un avertissement, choisis **Plus de détails → Installer quand même**. L'application n'est pas encore distribuée sur Google Play.
5. Lance WAKUP et crée ton profil sportif.
6. Au premier réveil créé, **autorise les notifications** : sans elles, Android ne peut pas afficher l'alarme.

**Mise à jour** : installe simplement le nouvel APK par-dessus l'ancien. Tes données sont conservées, car toutes les versions sont signées avec la même clé.

## Fiabilité du réveil

Certains fabricants arrêtent agressivement les applications en arrière-plan. L'écran **Profil → Fiabilité du réveil** vérifie chaque point et ouvre directement les bons réglages. Le bouton **Sonner dans 10 secondes** permet de contrôler le résultat, téléphone verrouillé.

| Réglage | Pourquoi |
| --- | --- |
| Notifications autorisées | Indispensable pour afficher l'alarme |
| Alarmes et rappels | Permet de sonner à la minute près |
| Affichage plein écran (Android 14+) | Affiche l'écran de réveil par-dessus l'écran de verrouillage |
| Batterie « Sans restriction » | Empêche le système de bloquer l'alarme |

Réglages par fabricant :

- **Samsung** : Paramètres → Batterie → Limites d'utilisation en arrière-plan. Retire WAKUP des applications en veille.
- **Xiaomi / Redmi / POCO** : Paramètres → Applications → WAKUP. Active **Démarrage automatique** et choisis **Économiseur de batterie → Aucune restriction**.
- **Huawei / Honor** : Paramètres → Batterie → Lancement d'applications → WAKUP → **Gérer manuellement**. Active les trois options.
- **OnePlus / OPPO / realme** : Paramètres → Batterie → Optimisation de la batterie → WAKUP → **Ne pas optimiser**.

⚠️ **« Forcer l'arrêt »** dans les paramètres Android annule toutes les alarmes de l'application. Rouvre WAKUP ensuite pour les reprogrammer. Fermer l'application depuis les applications récentes ne pose aucun problème.

## Vérifier le téléchargement

Chaque version publie un fichier `SHA256SUMS.txt`. Dans le dossier où se trouvent l'APK et ce fichier :

```bash
sha256sum -c SHA256SUMS.txt
```

Pour vérifier que l'APK a bien été signé par baysiva (outil `apksigner` du SDK Android) :

```bash
apksigner verify --print-certs wakup-<version>.apk
```

L'empreinte SHA-256 du certificat doit être exactement :

```text
EC:E7:60:3A:DB:8C:76:B5:05:8D:F8:02:80:B3:A1:8E:E1:61:42:E5:2F:99:4F:66:B4:03:4F:EB:97:F7:4E:8D
```

`apksigner` affiche la même valeur en minuscules et sans deux-points : `ece7603adb8c76b5058df80280b3a18ee16142e52f994f66b4034feb97f74e8d`.

## Configuration requise

| Plateforme | État |
| --- | --- |
| **Android 7.0 et plus** (API 24+) | ✅ Disponible : arm64-v8a, armeabi-v7a, x86, x86_64 |
| **iOS** | 🚧 En préparation (intégration AlarmKit prévue) |

- Environ 150 Mo d'espace libre.
- Aucune connexion Internet n'est nécessaire.
- **Compte facultatif** : la sauvegarde et la synchronisation demandent un serveur WAKUP accessible en **HTTPS**. Configure-le dans *Profil → Connexion → Serveur WAKUP*.

## Historique des versions

| Version | Date | Points clés |
| --- | --- | --- |
| [**1.0.0**](https://github.com/baysiva/wakup-releases/releases/tag/v1.0.0) | 2026-12-01 | Première version publique : réveil natif Android, défi calcul, 50 exercices, programmes débutant, intermédiaire et avancé, séance guidée, statistiques, séries et badges, fonctionnement hors ligne |

Le détail de chaque version se trouve dans les [notes de version](https://github.com/baysiva/wakup-releases/releases).

## Avertissement santé

WAKUP propose des exercices de remise en forme généraux et **ne remplace pas l'avis d'un professionnel de santé**. En cas de douleur, de vertige ou d'essoufflement inhabituel, arrête la séance. Consulte un médecin avant de commencer si tu as un problème de santé, une blessure ou si tu es enceinte.

## Signaler un problème

Ouvre une [issue](https://github.com/baysiva/wakup-releases/issues) en indiquant :

- la version de WAKUP ;
- le modèle du téléphone et la version d'Android ;
- les étapes pour reproduire le problème.

---

<div align="center">

© 2026 baysiva — tous droits réservés. Utilisation gratuite selon la [licence d'utilisation](LICENSE).

</div>
