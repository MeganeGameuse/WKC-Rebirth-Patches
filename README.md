# ⚜️ White Knight Chronicle - Rebirth — Patchs RPCS3

Patchs communautaires pour **White Knight Chronicles II** (US 01.01, `BLUS30784`) sur l'émulateur **RPCS3**.
Créés et maintenus par **MeganeGameuse**.

## Comment les utiliser
1. Ferme RPCS3. Télécharge le fichier `_patch.yml` qui t'intéresse (bouton **Download raw file**), ou `patches/White_Knight_ChronicleREBIRTH_patch.yml` pour tout avoir d'un coup. Ne le renomme pas.
2. Copie-le dans le dossier `patches` de RPCS3 (celui de `rpcs3.exe`), à côté de `patch.yml`. Choisis une seule méthode : le patch complet **ou** les modules séparés, jamais les deux.
3. Relance RPCS3, clic droit sur le jeu, **Manage Game Patches** (ou menu **Manage → Game Patches**), coche les patchs voulus pour `BLUS30784` et enregistre (**Save**). Lance ensuite le jeu à neuf.
4. Version prévue : **US 01.01 uniquement**. Ne pas activer deux versions du même module.

Tutoriel complet dans le Discord de la communauté : TUTO 03, forum installation-rpcs3.

## Les patchs
Un fichier par patch, plus deux fichiers complets qui regroupent tout.

| Fichier | Contenu | Auteur |
|---|---|---|
| `White_Knight_ChronicleREBIRTH_patch.yml` | **Patch complet** : tous les modules réunis | Compilation MeganeGameuse |
| `imported_patch.yml` | Identique au patch complet, au format `imported_patch.yml` de RPCS3 (ne pas l'utiliser en plus du patch complet) | Compilation MeganeGameuse |
| `Gameplay_Smart_Aggro_patch.yml` | Aggro de proximité réduite | MeganeGameuse |
| `HUD_Optimise_patch.yml` | HUD Optimise : monstre ciblé en haut de l'écran, présenté comme l'équipe (effet, faiblesses, cristaux, niveau doré, nom, PV, PM), et chronomètre des missions au-dessus de la mini-carte (une seule entrée, « HUD Optimise ») | MeganeGameuse |
| `Avatar_Personnalisation_libre_patch.yml` | Personnalisation d'avatar sans ticket (essai : sauvegarde avant test) | MeganeGameuse |
| `Georama_Free_Georama_patch.yml` | Free Georama, 70 recettes (ne fonctionne pas actuellement ; nécessite `g0101h.psarc.sdat`, non inclus) | MeganeGameuse |
| `GeoNet_Acces_Yuvi_patch.yml`, `GeoNet_Droits_NP_Yuvi_patch.yml` | Restauration GeoNet | **Yuvi** |
| `DLC_Restoration_Pack_patch.yml` | Restoration Pack DLC | **Tyler + Claude / Corazza + Claude** |
| `Equilibrage_Sans_bonus_EXP_RG_patch.yml`, `Equilibrage_Sans_bonus_butin_patch.yml` | Désactive les bonus des tickets | **Tyler + Claude** |

Détail des crédits : [CREDITS.md](CREDITS.md).

## État des patchs (28/12/2026)
- **HUD Optimise (panneau Cible)** : validé en jeu (v1.7), nouvelle présentation : le monstre ciblé s'affiche en haut de l'écran, comme l'équipe. De gauche à droite : buff ou debuff, faiblesses (la plus forte en élément et la plus forte en arme), cristaux, niveau en doré et nom (rouge sous 25 % de PV), avec les PV et PM en dessous. Le chronomètre des missions passe au-dessus de la mini-carte et la suit quand elle remonte en combat. Les alliés ciblés gardent le panneau d'origine. Sur les gros monstres, la faiblesse à une arme peut ne concerner qu'une partie du corps. Il remplace l'ancien `HUD_Cible_patch.yml` : décoche les anciennes entrées « HUD Cible » ou « HUD Optimise - … » avant d'importer la nouvelle version.
- **Avatar - Personnalisation libre** : à l'essai, faire une copie de sa sauvegarde avant.
- **Free Georama** : ne fonctionne pas actuellement.

## Un problème ?
| Symptôme | À vérifier |
|---|---|
| Le patch n'apparaît pas | Jeu `BLUS30784` en version 01.01, fichier non renommé, RPCS3 relancé |
| Le patch n'a aucun effet | Case cochée puis **Save**, jeu relancé à neuf |
| Plantage ou écran noir | Décocher tous les patchs, réactiver un par un, ne pas cumuler patch complet et modules |

Pour signaler un problème sur le Discord : version du jeu, version de RPCS3, patchs cochés et fichier `RPCS3.log`.

## Remerciements
Merci à **Yuvi**, **Corazza**, **Tyler** et à leur équipe pour leur travail, partagé sur le Discord de la communauté. Leurs patchs sont repris **non modifiés**, avec leur accord, et restent la propriété de leurs auteurs.

## Licence et usage
Les patchs de **MeganeGameuse** sont sous licence **CC BY-NC-ND 4.0** (voir [LICENSE.md](LICENSE.md)) : utilisation et partage autorisés en citant MeganeGameuse et le lien d'origine ; modification, vente et usage commercial interdits sans accord. Les patchs de Yuvi, Corazza, Tyler et du Discord restent sous la responsabilité de leurs auteurs : crédite-les toujours.
Aucun fichier du jeu n'est fourni : il faut posséder le jeu.

*White Knight Chronicle - Rebirth — MeganeGameuse*
