<div align="center">

<img src="media/cover.jpg" alt="Local Delivery" width="100%">

# 🚚 Local Delivery

**Un petit camion sur votre bureau, qui livre vos fichiers à votre autre PC.**<br>
Glissez, il charge, il part et il livre. Tout reste sur votre réseau local, chiffré, sans cloud.

[![Télécharger](https://img.shields.io/badge/⬇_Télécharger-Windows_10_%26_11-0A84FF?style=for-the-badge)](https://github.com/wifferio/LocalDelivery/releases/latest)

![Version](https://img.shields.io/github/v/release/wifferio/LocalDelivery?label=version&color=5E5CE6&style=flat-square)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white)
![Réseau local](https://img.shields.io/badge/réseau-100%25%20local-30D158?style=flat-square)
![Chiffrement](https://img.shields.io/badge/chiffrement-TLS%20mutuel-BF5AF2?style=flat-square)
![Langues](https://img.shields.io/badge/langues-FR%20·%20EN%20·%20RU%20·%20ZH%20·%20JA-FF9F0A?style=flat-square)

<br>

<img src="media/demo.gif" alt="Démonstration : le camion livre des fichiers d'un PC à l'autre" width="100%">

<sub>▶ <a href="media/demo.mp4"><b>Voir la vidéo complète en haute définition (52 s)</b></a></sub>

</div>

<br>

## Pourquoi Local Delivery ?

Envoyer un fichier à l'ordinateur d'à côté ne devrait pas demander une clé USB, un compte cloud ou un partage réseau compliqué.
Avec **Local Delivery**, il suffit de **déposer vos fichiers sur le camion**. Il les emmène lui-même à votre autre PC, sur votre réseau, sans passer par Internet.

<table>
<tr>
<td width="33%" align="center"><h3>🎯 Ultra simple</h3>Glisser-déposer. Aucun réglage réseau, les PC se trouvent tout seuls.</td>
<td width="33%" align="center"><h3>🔒 Privé</h3>Vos fichiers ne quittent jamais votre réseau local. Pas de cloud, pas de compte, pas de pub.</td>
<td width="33%" align="center"><h3>✨ Vivant</h3>Un camion animé, personnalisable, qui donne envie d'envoyer des fichiers.</td>
</tr>
</table>

<br>

## Comment ça marche

| | |
|:---:|:---|
| <img src="media/step-drag.jpg" width="440"> | <h3>① Glissez vos fichiers sur le camion</h3>Fichiers ou dossiers complets, en une fois. La remorque s'ouvre, les colis entrent, et la plaque indique **vers quel PC** ils partent. |
| <img src="media/step-transfer.jpg" width="440"> | <h3>② Il part livrer</h3>Le camion démarre et quitte l'écran. Une pastille affiche la **progression**, la **vitesse** et le **temps restant**. La livraison passe par une connexion chiffrée, directement d'un PC à l'autre. |
| <img src="media/step-arrival.jpg" width="440"> | <h3>③ Il arrive sur l'autre PC</h3>Le camion entre à l'écran avec un badge **« livraison disponible »** et une notification discrète. Chaque fichier a été vérifié (SHA-256). |
| <img src="media/step-unload.jpg" width="440"> | <h3>④ Un clic pour décharger</h3>Les colis sortent de la remorque et vos fichiers sont rangés dans votre dossier de réception. Vous pouvez aussi activer le **déchargement automatique**. |

Et ça marche **dans les deux sens** 🔁

<br>

## Le Garage : personnalisez tout

Un **clic sur le camion** ouvre le Garage. Chaque réglage s'applique **en direct**.

<div align="center">
<img src="media/presets.jpg" alt="Les 8 modèles de camion" width="100%">
</div>

<br>

| | |
|:---:|:---|
| <img src="media/garage-colors.jpg" width="440"> | <h3>🎨 Apparence</h3>8 modèles prêts à l'emploi, couleur de la **cabine**, de la **remorque** et de la **bande décorative** (ou n'importe quel code `#RRGGBB`), **texte** sur la remorque. |
| <img src="media/garage-position.jpg" width="440"> | <h3>📍 Position</h3>Choix de l'**écran** (multi-écrans), placement en un clic dans un coin, **flèches** pour le déplacer au pixel près, **taille**, **transparence** au repos, premier plan. |
| <img src="media/garage-trips.jpg" width="440"> | <h3>🛣️ Trajets</h3>Départ **à droite, à gauche ou en fondu**, retour par le côté de votre choix, **orientation** au repos (avec demi-tour animé), **vitesse** des animations, fumée, petites animations au repos, aperçu du trajet. |

**⚙️ Général :** langue (🇫🇷 Français · 🇬🇧 English · 🇷🇺 Русский · 🇨🇳 中文 · 🇯🇵 日本語, changement instantané), dossier de réception, ordinateur de destination, **démarrage avec Windows**, déchargement automatique, notifications.

<br>

## Sécurité

<div align="center"><img src="media/security.jpg" alt="Sécurité" width="100%"></div>

<br>

- **100 % réseau local.** Aucun serveur externe, aucun cloud, aucune connexion venant d'Internet n'est acceptée.
- **Chiffrement TLS mutuel.** Chaque PC possède sa propre identité cryptographique. Après l'association, seul l'appareil reconnu peut vous livrer.
- **Association confirmée par code.** Au premier contact, un code à 6 chiffres s'affiche sur les deux écrans. Vous acceptez seulement s'ils sont identiques, ce qui protège contre l'interception.
- **Intégrité SHA-256.** Chaque fichier est vérifié de bout en bout, y compris après une reprise.
- **Reprise automatique.** En cas de coupure, le transfert repart là où il s'était arrêté.
- **Rien de superflu.** Les livraisons sont vidées après déchargement ou refus. Aucune télémétrie, aucune publicité.

<br>

## Installation

1. Téléchargez **`LocalDelivery-Setup.exe`** depuis la [page des versions](https://github.com/wifferio/LocalDelivery/releases/latest).
2. Lancez-le sur **chacun de vos deux PC**. L'installateur configure aussi le pare-feu Windows, **uniquement pour les réseaux privés**.
3. Ouvrez Local Delivery : la fenêtre d'association apparaît. Choisissez l'autre PC, vérifiez que **le même code** s'affiche des deux côtés, et acceptez.
4. Glissez vos fichiers sur le camion. C'est tout ! 🎉

> [!IMPORTANT]
> Vos deux PC doivent être sur le **même réseau**, et ce réseau doit être en mode **« Privé »** dans Windows
> (*Paramètres › Réseau et Internet › Propriétés*).

> [!TIP]
> Vous préférez ne rien installer ? Une **version portable** (`LocalDelivery.exe`) est aussi disponible dans les versions.
> Dans ce cas, autorisez-la dans le pare-feu quand Windows le demande, en cochant uniquement **« Réseaux privés »**.

### Configuration requise

| | |
|---|---|
| Système | Windows 10 (1809+) ou Windows 11, 64 bits |
| Réseau | Deux PC sur le même réseau local (Wi-Fi ou câble) |
| Espace disque | ~150 Mo |
| Dépendances | Aucune, tout est inclus |

<br>

## Questions fréquentes

<details>
<summary><b>Les deux PC ne se voient pas</b></summary>

Vérifiez que Local Delivery est ouvert sur les deux PC, qu'ils sont sur le même réseau, et que ce réseau est en mode **Privé** dans Windows.
Certains réseaux Wi-Fi « invités » isolent les appareils entre eux : utilisez votre réseau principal.
</details>

<details>
<summary><b>Est-ce que mes fichiers passent par Internet ?</b></summary>

Non, jamais. Les PC communiquent directement entre eux sur votre réseau local. Les connexions venant d'adresses extérieures sont systématiquement refusées.
</details>

<details>
<summary><b>Le glisser-déposer ne fonctionne pas</b></summary>

Ne lancez pas Local Delivery « en tant qu'administrateur » : Windows bloque le glisser-déposer entre une application administrateur et l'Explorateur.
</details>

<details>
<summary><b>Le camion a disparu</b></summary>

Il est peut-être masqué : cliquez sur l'icône Local Delivery dans la zone de notification de la barre des tâches.
</details>

<details>
<summary><b>Le transfert a été coupé</b></summary>

Pas de panique : cliquez sur **Reprendre** dans la notification ou dans l'historique des livraisons. Seule la partie manquante est renvoyée.
</details>

<details>
<summary><b>Comment désinstaller ?</b></summary>

*Paramètres Windows › Applications › Local Delivery › Désinstaller.* Les règles du pare-feu et le démarrage automatique sont retirés, et l'effacement de vos données vous est proposé.
</details>

<br>

## Licence

Local Delivery est un **logiciel gratuit, distribué uniquement sous forme d'exécutable**. Son code source n'est pas public.
Vous pouvez l'installer et l'utiliser librement. Sa modification, sa décompilation et sa redistribution sont interdites : voir [LICENSE](LICENSE).

<div align="center">
<br>
<sub>Fait avec ❤️ et beaucoup de petits colis.</sub>
</div>
