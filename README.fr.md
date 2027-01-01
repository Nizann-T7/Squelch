<p align="center"><img src="images/banner.png" alt="Squelch" width="720"></p>

<p align="center"><b>Le vrai son de la radio pour vPilot</b><br><a href="README.md">English</a> · <a href="../../releases/latest">Télécharger</a> · <a href="CHANGELOG.fr.md">Versions</a> · <a href="../../issues/new/choose">Signaler un problème</a></p>

<p align="center"><img src="https://img.shields.io/github/v/release/Nizann-T7/Squelch?label=version&color=2e7d5a" alt="Dernière version"> <img src="https://img.shields.io/github/downloads/Nizann-T7/Squelch/total?label=t%C3%A9l%C3%A9chargements&color=2e7d5a" alt="Téléchargements"> <img src="https://img.shields.io/badge/MSFS-2020%20%7C%202024-262b34" alt="MSFS 2020 et 2024"> <img src="https://img.shields.io/badge/prix-gratuit-262b34" alt="Gratuit"></p>

Squelch donne aux voix de VATSIM le son d'une vraie radio d'avion de ligne : le timbre du casque de pilote ou du haut-parleur du cockpit, le souffle, les clics, et le sifflement quand deux personnes parlent en même temps. Il a été réglé à l'oreille et par la mesure, sur de vrais enregistrements.

**[Fonctions](#ce-que-ça-change)** · **[Installer](#installer)** · **[Avions](#ce-quil-faut)** · **[GSX](#le-personnel-au-sol-avec-gsx)** · **[Aide](#un-problème-)** · **[Vie privée](#vie-privée)**

## Ce que ça change

- **Casque ou haut-parleur du cockpit**, en automatique : haut-parleur au parking et en croisière, casque le reste du temps. Un bouton du joystick peut aussi le faire. Au haut-parleur, la voix se mêle au bruit du cockpit, comme en vrai.
- **Suit votre panneau radio** : tournez VHF 1 ou VHF 2 dans le cockpit, le volume suit. Une radio coupée devient muette.
- **Des voix au même niveau** : un pilote au micro faible s'entend aussi bien que le contrôleur.
- **La distance** : plus de souffle quand le contrôleur est loin, et des mots hachés en limite de portée si vous le voulez.
- **Haut-parleur en 3D** (en option) : le haut-parleur reste à sa place quand vous tournez la tête, et s'éloigne quand vous reculez. Il faut MSFS 2024.
- **Le son HF** sur les fréquences océaniques de Shanwick, Gander et New York : le souffle continue tant que vous êtes sur la fréquence.
- **SELCAL** : les vrais tons de votre code sur une fréquence océanique, puis un buzzer Airbus quand vous volez en Airbus. Le code vient tout seul de vPilot.
- **GSX** : le personnel au sol vous parle dans l'interphone. Les annonces et les passagers gardent leur son normal.
- **Dans la tablette de MSFS 2024** : tous les réglages sont dans le cockpit, sans revenir au bureau.

<p align="center"><img src="images/tablet-radio-fr.png" alt="Squelch sur la tablette de MSFS 2024, page Radio" width="49%"> <img src="images/tablet-effects-fr.png" alt="Squelch sur la tablette de MSFS 2024, page Effets" width="49%"></p>

## Installer

1. Fermez vPilot, puis téléchargez et lancez **[Squelch-Setup.exe](../../releases/latest)**.
2. Dans vPilot, ouvrez **Settings > Audio** :
   - **Output Device** : choisissez une sortie que vous n'écoutez pas (l'HDMI d'un écran, une sortie numérique...). Sinon, vous entendez chaque voix deux fois.
   - Cochez **Disable realistic ATC audio effects**.
3. Dans MSFS 2024, ouvrez la tablette du cockpit, puis l'app **Squelch**. Choisissez votre casque et appuyez sur **Démarrer**.

Squelch s'ouvre et se ferme ensuite tout seul avec vPilot. Ne réduisez pas vPilot dans la barre des tâches ; il peut rester caché derrière MSFS.

**Windows peut afficher « Windows a protégé votre ordinateur »**, car l'installateur n'est pas signé (un certificat se paie chaque année). Cliquez sur *Informations complémentaires*, puis *Exécuter quand même*. Ne téléchargez Squelch que depuis cette page.

## Ce qu'il faut

- Windows 10 (version 2004) ou Windows 11, 64 bits
- vPilot
- MSFS 2024 pour l'app de la tablette. Avec MSFS 2020, Squelch utilise sa propre fenêtre.

| Avion | Couper ou écouter une radio | Volume des molettes |
|---|---|---|
| Famille A320 Fenix | Oui | Oui |
| Airbus iniBuilds | Oui | Oui |
| Synaptic A220 | Oui | VHF 1 et 2 (haut-parleur : voir PS) |
| PMDG 777 | Oui | Avec un petit mod (voir PS) |
| PMDG 737 | Encore en test | Encore en test |
| Les autres avions | Pas encore | Pas encore |

Le son radio marche dans tous les avions, même quand les boutons ne sont pas suivis.

**PS : deux petits mods en plus**, avec l'accord de PMDG et de Synaptic. Décompressez le fichier, copiez le dossier dans votre dossier Community, puis relancez MSFS.

- **[PMDG 777](../../releases/tag/v0.2)** (`Squelch-ACP-PMDG-777.zip`) : les molettes de volume des panneaux audio tournent, et Squelch les suit. Pour la version **2.4.147** du 777.
- **[Synaptic A220](../../releases/tag/v0.2)** (`Squelch-ACP-A220.zip`) : un clic gauche tire ou enfonce les boutons, et le bouton du haut-parleur règle le volume. Pour la version **1.0.14** de l'A220.

Avant chaque mise à jour de l'avion, supprimez le dossier du mod : il est fait pour une version précise.

## Le personnel au sol avec GSX

Pour entendre le personnel au sol dans l'interphone :

1. Dans les réglages audio de GSX, mettez **Communications Audio Device** sur une sortie que vous n'écoutez pas. Ce peut être la même que celle de vPilot.
2. Dans Squelch, ouvrez **Options** et choisissez la même sortie dans **Voix du mécano au sol (GSX)**.

Les camions et les bagages gardent leur son normal.

## Un problème ?

Cliquez d'abord sur **Tout va bien ?** dans Squelch : il vérifie votre installation et vous dit quoi changer. **Tester le son** joue une voix sans être connecté.

| Ce qui arrive | Quoi faire |
|---|---|
| Vous entendez chaque voix deux fois | Dans vPilot, mettez **Output Device** sur une sortie que vous n'écoutez pas. |
| Vous n'entendez pas l'ATC | Vérifiez que Squelch est démarré et que votre VHF n'est pas à zéro dans le cockpit. |
| Il y a du souffle en permanence, ou un son étouffé | Dans vPilot, cochez **Disable realistic ATC audio effects**. |
| Les boutons ne font rien | Tournez une fois VHF 1, puis VHF 2. Vérifiez que votre avion est dans le tableau plus haut. |
| La mauvaise radio se coupe | Ne réduisez pas vPilot dans la barre des tâches. |
| Vous n'entendez pas les tons SELCAL | Tapez votre code dans la fenêtre de connexion de vPilot, et relancez vPilot une fois après une mise à jour. |
| L'app n'est pas dans la tablette | Relancez MSFS 2024 après l'installation. |
| Le personnel au sol est muet | Choisissez la même sortie dans GSX et dans Squelch (voir plus haut). |
| Plus d'ATC après la désinstallation | Dans vPilot, remettez votre casque dans **Output Device**. |

Toujours bloqué ? Dans Squelch, **Options > Signaler un problème** met un fichier sur votre bureau. [Ouvrez un signalement](../../issues/new/choose) et joignez-le. Il ne contient ni votre identifiant VATSIM, ni votre nom Windows, ni enregistrement.

## Mises à jour

Squelch s'en occupe : une nouvelle version s'installe toute seule, juste avant son ouverture, jamais pendant qu'il tourne. vPilot peut rester ouvert. Une page **Nouveautés** dit ensuite ce qui a changé. Toutes les versions sont dans la [liste des versions](CHANGELOG.fr.md). Depuis la 0.1, cliquez une fois sur le bouton bleu. Les deux mods se mettent à jour à la main.

## Vie privée

- Squelch traite le son de vPilot et, si vous le choisissez, celui du personnel au sol de GSX. Il mesure aussi le niveau sonore du PC pour régler le volume. Il n'ouvre jamais votre micro et ne change rien à ce que les autres entendent de vous.
- Aucun son n'est enregistré ni envoyé.
- Il ne lit jamais les réglages de vPilot ni votre identifiant VATSIM. vPilot lui donne seulement votre code SELCAL.
- Il télécharge les listes publiques de VATSIM (stations et vols) et cherche ses mises à jour sur cette page. Les deux se désactivent.

## Désinstaller

Paramètres de Windows > Applications > Squelch. Tout est retiré : le programme, vos réglages, l'app de la tablette, le plugin vPilot et les deux mods. Le SELCAL de vPilot est remis en place. Remettez ensuite votre casque dans vPilot.

---

Squelch est un projet indépendant, sans lien avec VATSIM, vPilot, Microsoft ou les créateurs d'avions.
