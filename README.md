<div align="center">

<img src="assets/banniere.svg" alt="White Knight Chronicle Rebirth" width="100%">

<p><b>Des patchs pour White Knight Chronicles II sur l’émulateur RPCS3.</b><br>
Versions US 01.01 (<code>BLUS30784</code>) et JAP 01.15 (<code>BCJS30042</code>) · créés et maintenus par MeganeGameuse.</p>

<p>
<a href="https://github.com/MeganeGameuse/WKC-Rebirth-Patches/raw/main/patches/White_Knight_ChronicleREBIRTH_patch.yml"><img alt="Télécharger : patch complet" src="https://img.shields.io/badge/Télécharger-patch_complet-c9a54c?style=for-the-badge&labelColor=0f131c"></a>
<a href="#installation-en-4-étapes"><img alt="Versions : US 01.01 et JAP 01.15" src="https://img.shields.io/badge/Versions-US_01.01_·_JAP_01.15-8957e5?style=for-the-badge&labelColor=0f131c"></a>
<a href="#état-des-patchs"><img alt="Mis à jour : 31/12/2026" src="https://img.shields.io/badge/Mis_à_jour-31/12/2026-2ea043?style=for-the-badge&labelColor=0f131c"></a>
</p>

<p><a href="#installation-en-4-étapes">Installation</a> · <a href="#les-patchs">Les patchs</a> · <a href="#état-des-patchs">État</a> · <a href="#un-problème">Dépannage</a> · <a href="#remerciements">Crédits</a></p>

</div>

## Installation en 4 étapes

| 1️⃣ Télécharger | 2️⃣ Importer | 3️⃣ Cocher | 4️⃣ Jouer |
|:-:|:-:|:-:|:-:|
| le fichier<br>`_patch.yml` | glisse-le dans<br>**Manage → Game Patches** | les patchs voulus,<br>puis **Save** | lance le jeu<br>à neuf |

<div align="center">

<a href="https://github.com/MeganeGameuse/WKC-Rebirth-Patches/raw/main/patches/White_Knight_ChronicleREBIRTH_patch.yml"><img alt="Télécharger : tous les patchs en un fichier" src="https://img.shields.io/badge/Télécharger-tous_les_patchs_en_un_fichier-c9a54c?style=for-the-badge&labelColor=0f131c"></a>

</div>

<details open>
<summary><b>Voir les étapes détaillées</b></summary>
<br>

1. Télécharge le fichier `_patch.yml` qui t'intéresse (bouton **Download raw file**), ou `patches/White_Knight_ChronicleREBIRTH_patch.yml` pour tout avoir d'un coup. Ne le renomme pas.
2. Ouvre RPCS3, menu **Manage → Game Patches**. Glisse le fichier dans cette fenêtre, puis choisis **Import** (un seul fichier à la fois). Ne le copie pas dans le dossier `patches` : RPCS3 0.0.44 ignore les fichiers séparés placés à la main. Choisis une seule méthode : le patch complet **ou** les modules séparés, jamais les deux.
3. Dans la même fenêtre, coche les patchs voulus pour ton jeu (`BLUS30784` ou `BCJS30042`) et enregistre (**Save**). Lance ensuite le jeu à neuf.
4. Versions prévues : **US 01.01** et **JAP 01.15**. Chaque fichier contient les deux : RPCS3 applique celle de ton jeu. Ne pas activer deux versions du même module.

Tutoriel complet dans le Discord de la communauté : TUTO 03, forum installation-rpcs3.

</details>

## Les patchs

Un fichier par patch, plus deux fichiers complets qui regroupent tout.

| Fichier | Contenu | Auteur |
|---|---|---|
| `White_Knight_ChronicleREBIRTH_patch.yml` | **Patch complet** : tous les modules réunis | Compilation MeganeGameuse |
| `imported_patch.yml` | Identique au patch complet, au format `imported_patch.yml` de RPCS3 (ne pas l'utiliser en plus du patch complet) | Compilation MeganeGameuse |
| `Gameplay_Smart_Aggro_patch.yml` | Aggro de proximité réduite | MeganeGameuse |
| `HUD_Optimise_patch.yml` | HUD Optimise : monstre ciblé en haut de l'écran, présenté comme l'équipe (effet, faiblesses, cristaux, niveau doré, nom, PV, PM), et chronomètre des missions au-dessus de la mini-carte (une seule entrée, « HUD Optimise ») | MeganeGameuse |
| `Avatar_Personnalisation_libre_patch.yml` | Personnalisation d'avatar sans ticket (copie de sauvegarde conseillée avant) | MeganeGameuse |
| `Georama_Free_Georama_patch.yml` | Free Georama, 70 recettes (ne fonctionne pas actuellement ; nécessite `g0101h.psarc.sdat`, non inclus) | MeganeGameuse |
| `GeoNet_Acces_Yuvi_patch.yml`, `GeoNet_Droits_NP_Yuvi_patch.yml` | Restauration GeoNet | **Yuvi** |
| `DLC_Restoration_Pack_patch.yml` | Restoration Pack DLC | **Tyler + Claude / Corazza + Claude** |
| `Equilibrage_Sans_bonus_EXP_RG_patch.yml`, `Equilibrage_Sans_bonus_butin_patch.yml` | Désactive les bonus des tickets | **Tyler + Claude** |

Détail des crédits : [CREDITS.md](CREDITS.md).

## État des patchs

> [!NOTE]
> Situation au **31/12/2026**.

- ✅ **Version JAP 01.15** : les mêmes modules que la version US, dans les mêmes fichiers.
- ✅ **HUD Optimise (v1.8)** : validé en jeu. Niveau à 3 chiffres et PV au-delà de 9999.
- ✅ **Avatar - Personnalisation libre (v1.0)** : validé en jeu. Fais une copie de ta sauvegarde avant. Si tu avais l'ancienne entrée « (essai) », décoche-la.
- ⛔ **Free Georama** : ne fonctionne pas actuellement.

<details>
<summary><b>Tout savoir sur HUD Optimise</b></summary>
<br>

- Validé en jeu (v1.7), nouvelle présentation : le monstre ciblé s'affiche en haut de l'écran, comme l'équipe.
- De gauche à droite : buff ou debuff, faiblesses (la plus forte en élément et la plus forte en arme), cristaux, niveau en doré et nom (rouge sous 25 % de PV), avec les PV et PM en dessous.
- Le chronomètre des missions passe au-dessus de la mini-carte et la suit quand elle remonte en combat.
- Les alliés ciblés gardent le panneau d'origine.
- Sur les gros monstres, la faiblesse à une arme peut ne concerner qu'une partie du corps.
- Il remplace l'ancien `HUD_Cible_patch.yml` : décoche les anciennes entrées « HUD Cible » ou « HUD Optimise - … » avant d'importer la nouvelle version.

</details>

> [!WARNING]
> Fais une copie de ta sauvegarde avant d’essayer un nouveau patch. Aucun fichier du jeu n’est fourni.

## Un problème

<details>
<summary><b>Le patch n'apparaît pas</b></summary>
<br>

- Importe le fichier par **Manage → Game Patches** au lieu de le copier dans le dossier `patches`.
- Le nom du fichier doit finir par `patch.yml` (sans « (1) »).
- Le jeu doit être `BLUS30784` en version 01.01, ou `BCJS30042` en version 01.15.

</details>

<details>
<summary><b>Le patch n'a aucun effet</b></summary>
<br>

Case cochée puis **Save**, jeu relancé à neuf

</details>

<details>
<summary><b>Plantage ou écran noir</b></summary>
<br>

Décocher tous les patchs, réactiver un par un, ne pas cumuler patch complet et modules

</details>

Pour signaler un problème sur le Discord : version du jeu, version de RPCS3, patchs cochés et fichier `RPCS3.log`.

## Remerciements

Merci à **Yuvi**, **Corazza**, **Tyler** et à leur équipe pour leur travail, partagé sur le Discord de la communauté. Leurs patchs sont repris avec leur accord : la partie US n’est **pas modifiée**, la partie JAP est une adaptation des mêmes patchs. Ils restent la propriété de leurs auteurs.

## Licence et usage

Les patchs de **MeganeGameuse** sont sous licence **CC BY-NC-ND 4.0** (voir [LICENSE.md](LICENSE.md)) : utilisation et partage autorisés en citant MeganeGameuse et le lien d'origine ; modification, vente et usage commercial interdits sans accord. Les patchs de Yuvi, Corazza, Tyler et du Discord restent sous la responsabilité de leurs auteurs : crédite-les toujours.
Aucun fichier du jeu n'est fourni : il faut posséder le jeu.

*White Knight Chronicle - Rebirth — MeganeGameuse*
