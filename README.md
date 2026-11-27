# Clés USB bootables : diagnostic et réparation

**Auteur :** Junaid Saleem — BTS SIO, option SISR  
**Contexte :** SAE « Installation d’un poste pour le développement ».

## Objectif

Créer des clés USB bootables avec des distributions Linux légères (Slitaz et Slax), puis diagnostiquer les problèmes rencontrés lors du flash ou du démarrage.

## Outils utilisés

- **Balena Etcher** : copie une image ISO sur une clé USB.
- **Rufus** : crée une clé USB bootable et peut générer une table de partition.
- **Gestion des disques Windows** (`diskmgmt.msc`) : permet de gérer les volumes et partitions.

## Problème 1 : Windows ne lit plus la clé après le flash

**Symptôme :** la clé est détectée par le système, mais n’apparaît plus dans l’explorateur.

**Cause observée pendant le TP :** le flash a modifié la table de partition et appliqué un système de fichiers Linux que Windows ne sait pas lire directement.

**Manipulation réalisée :**

1. Ouvrir **Exécuter** avec `Win + R`.
2. Saisir `diskmgmt.msc`.
3. Repérer l’espace non alloué de la clé USB.
4. Créer un nouveau volume simple.
5. Formater en FAT32 ou NTFS selon le besoin.

La clé redevient alors lisible sous Windows. Attention à sélectionner le bon disque : le formatage efface les données du volume sélectionné.

## Problème 2 : la clé n’apparaît pas dans le menu de démarrage du BIOS

### Cas Slitaz : compatibilité UEFI / Legacy

**Symptôme :** la clé est absente de la liste des périphériques de démarrage.

**Cause identifiée pendant le TP :** la clé utilisée était compatible avec le mode Legacy, alors que le BIOS était configuré en UEFI.

**Résolution testée :** passer le mode de démarrage du BIOS de UEFI à Legacy. La clé a alors été reconnue et Slitaz a démarré.

### Cas Slax : absence de table de partition

**Symptôme :** erreur lors du flash avec Balena Etcher, puis clé absente du menu BOOT du BIOS.

**Cause identifiée pendant le TP :** l’image utilisée ne contenait pas de table de partition compatible avec le BIOS dans ce scénario.

**Résolution testée :** recréer la clé avec Rufus, qui détecte l’absence de table de partition et en crée une (schéma MBR dans le TP).

## Leçon retenue

Balena Etcher et Rufus ne répondent pas toujours aux mêmes besoins. Le choix de l’outil dépend de l’image et du mode de démarrage visé. Après un flash, une clé peut aussi nécessiter une nouvelle partition pour être à nouveau exploitable sous Windows.

## Compétences travaillées

- Création de supports USB bootables.
- Diagnostic de problèmes de démarrage.
- Différences entre UEFI et Legacy.
- Gestion des partitions sous Windows.

## Auteur

Junaid Saleem — [LinkedIn](https://linkedin.com/in/junaidsaleem-contact)
