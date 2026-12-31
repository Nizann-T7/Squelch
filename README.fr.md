<p align="center"><img src="images/banner.png" alt="Squelch" width="720"></p>

<p align="center"><b>Le vrai son de la radio pour vPilot</b><br><a href="README.md">English</a> · <a href="../../releases/latest">Télécharger</a></p>

Squelch donne aux voix de VATSIM le son d'une vraie radio d'avion de ligne : le timbre du casque de pilote ou du haut-parleur du cockpit, le souffle, les clics, et le sifflement quand deux personnes parlent en même temps. Il a été réglé à l'oreille et par la mesure, sur de vrais enregistrements.

> **Version bêta.** Elle est gratuite et des testeurs volent déjà avec, mais il peut rester des défauts. Merci de [signaler les problèmes](../../issues).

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

## Mises à jour

Squelch s'en occupe : une nouvelle version s'installe toute seule, juste avant son ouverture, jamais pendant qu'il tourne. Une page **Nouveautés** dit ensuite ce qui a changé. Depuis la 0.1, cliquez une fois sur le bouton bleu. Les deux mods se mettent à jour à la main.

## Vie privée

- Squelch écoute seulement le son de vPilot. Il n'ouvre jamais votre micro et ne change rien à ce que les autres entendent de vous.
- Aucun son n'est enregistré ni envoyé.
- Il ne lit jamais les réglages de vPilot ni votre identifiant VATSIM.
- Il télécharge les listes publiques de VATSIM (stations et vols) et cherche ses mises à jour sur cette page. Les deux se désactivent.

## Désinstaller

Paramètres de Windows > Applications > Squelch. Tout est retiré : le programme, vos réglages, l'app de la tablette, le plugin vPilot et les deux mods. Le SELCAL de vPilot est remis en place. Remettez ensuite votre casque dans vPilot.

---

Squelch est un projet indépendant, sans lien avec VATSIM, vPilot, Microsoft ou les créateurs d'avions.
