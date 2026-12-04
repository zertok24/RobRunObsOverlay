# RobRunObsOverlay

Un overlay OBS qui affiche en direct les stats de ton wipe **ROB RUN** : parties, % de survie, morts, KO, objet en main, ping et chrono de la partie en cours.

Il tourne sur ton PC et affiche le résultat dans une source Navigateur d'OBS. Rien à installer à part l'exe.

> Outil non officiel, sans lien avec Kefir ni ROB RUN. Il ne touche pas à la mémoire du jeu et n'injecte rien.

---

## Ce que l'overlay affiche

| Élément | Description |
|---|---|
| **Wipe · jour X** | Le numéro du jour depuis le début du wipe |
| **% de survie** | Parties terminées en vie sur le total de parties terminées |
| **Parties** | Nombre de parties jouées en tant que robber |
| **Morts** | Morts pendant une partie |
| **KO** | Mises à terre pendant une partie, puis réanimé |
| **Objet en main** | L'arme ou l'objet que tu tiens |
| **Ping** | Ton ping vers le serveur de jeu |
| **Chrono** | « Partie en cours 3:12 » pendant un run, puis « Dernière partie 6:57 » |

### Comment les parties sont comptées

- Une **partie** commence quand tu deviens robber à Looty Bay, et se termine quand tu quittes la map.
- Elle est **perdue** si tu es mort pendant, sinon **réussie** (sortie en vie).
- Les **morts et KO** ne comptent que pendant une partie : mourir dans une colonie ou un centre de vente n'est pas compté.
- Un KO suivi d'une mort sans réanimation compte **uniquement comme une mort**.
- Les stats se **cumulent entre les sessions de jeu**, tu n'as rien à faire.

---

## Installation

1. Télécharge `RobRunObsOverlay.exe` depuis la [dernière release](https://github.com/zertok24/RobRunObsOverlay/releases/latest).
2. Lance-le et **laisse la fenêtre ouverte** (tu peux la réduire).
3. Au premier lancement, une page Twitch s'ouvre : clique sur **Autoriser** (voir [Accès réservé](#accès-réservé)).
4. La page **Choisir son overlay** s'ouvre dans ton navigateur (voir [Choisir son overlay](#choisir-son-overlay)). Clique sur **Copier** sous la disposition qui te plaît.
5. Dans OBS : **Sources → + → Navigateur**, colle l'adresse copiée, puis règle la largeur et la hauteur indiquées sur la page.

> Si le port 47821 est déjà pris, l'app prend le suivant (47822...). Utilise toujours l'adresse affichée dans la fenêtre.

**Lance l'app avant de devenir robber** : si elle démarre en pleine partie, cette partie n'est pas détectée.

---

## Choisir son overlay

L'app propose plusieurs dispositions des mêmes stats. La page `http://localhost:47821/overlays` les affiche toutes en direct, avec un fond de prévisualisation au choix (sombre, clair, vert, damier). Dans OBS le fond est toujours transparent.

| Overlay | Taille OBS | Description |
|---|---|---|
| **Classique** | 340 × 360 | Carte complète : survie en grand, compteurs, chrono et objet en main |
| **Barre horizontale** | 900 × 80 | Une seule ligne, à placer en haut ou en bas de l'écran |
| **Maxi compact** | 440 × 58 | Une petite ligne : survie et compteurs seulement, sans chrono ni objet |
| **Compact** | 260 × 205 | Petit bloc : survie, compteurs et chrono |
| **Texte seul** | 240 × 215 | Sans fond, texte avec contour |

Chaque overlay a sa propre adresse (`/overlay/classique`, `/overlay/barre`, `/overlay/maxi`, `/overlay/compact`, `/overlay/minimal`). L'ancienne adresse `http://localhost:47821/` affiche toujours le Classique : si tu l'utilisais déjà dans OBS, rien ne change.

---

## Dans la fenêtre : 4 touches

| Touche | Action |
|---|---|
| **R** | Nouveau wipe : remet toutes les stats à zéro (avec confirmation O/N) |
| **O** | Rouvre la page de choix des overlays dans le navigateur |
| **A** | Active ou désactive le démarrage automatique avec Windows (l'état actuel est affiché) |
| **S** | Lie ou délie ton compte [nttm.online](https://nttm.online) (voir ci-dessous) |

---

## Fonctionnalités

- **Démarrage automatique** avec Windows, sans ouvrir de fenêtre de navigateur. Désactivable avec la touche **A**.
- **Mise à jour automatique** : à chaque lancement, l'app vérifie s'il existe une version plus récente et se met à jour toute seule. Tes stats sont conservées.
- **Aucune installation** : un simple `.exe`, pas besoin de Python.
- **Données locales** : tes stats restent sur ton PC.

---

## Stats sur nttm.online (optionnel)

Tu peux afficher ton wipe en cours et l'historique de tes wipes sur [nttm.online](https://nttm.online).

1. Dans la fenêtre, appuie sur **S**. Une page s'ouvre : connecte-toi avec Discord et vérifie que le code affiché est le même que dans la fenêtre, puis clique sur **Autoriser**. C'est à faire une seule fois.
2. L'exe envoie ensuite tout seul tes compteurs de wipe (parties jouées, sorties vivantes, morts, jour du wipe, durée de la dernière partie) quand ils changent. Rien n'est envoyé tant que tu n'as pas fait ça. Ces stats ne sont visibles que par toi sur le site.
3. Pour arrêter : appuie à nouveau sur **S** et confirme (l'appareil est aussi délié côté site). Tu peux aussi le faire depuis le site (menu profil → Stats de raid → Délier). Tu peux lier jusqu'à 3 overlays.

L'envoi est léger (quelques centaines d'octets, au plus une fois toutes les 30 secondes) et se fait en arrière-plan : il ne change rien à l'overlay ni à ta connexion. Le fichier log du jeu n'est jamais envoyé. Une remise à zéro (touche **R**) archive le wipe sur le site et en démarre un nouveau.

---

## Accès réservé

L'outil est réservé aux **abonnés** de la chaîne Twitch [zertook](https://www.twitch.tv/zertook) et à ses **modérateurs**.

- Au **premier lancement**, une page Twitch s'ouvre : clique sur **Autoriser**. C'est la seule manipulation.
- Aux lancements suivants, la vérification se fait **toute seule**, en quelques secondes.
- L'app peut seulement lire si tu es abonné ou modérateur de la chaîne. Elle n'a accès à rien d'autre sur ton compte.
- Sans connexion internet, l'app démarre quand même si ta dernière vérification date de moins de 3 jours.
- Si l'app reste inutilisée plus de 30 jours, Twitch demande de cliquer à nouveau sur **Autoriser**.

---

## Ce qui n'est pas suivi

Le jeu n'écrit pas ces informations dans son fichier log, l'overlay ne peut donc pas les afficher :

- les **kills**
- les **arrestations**
- les montants d'**argent** et le **butin**
- les événements de **clan** (revendications, attaques)

## Limites connues

- Une partie interrompue (crash du jeu, déconnexion) est comptée comme réussie.
- Windows uniquement.
- Certains antivirus peuvent signaler à tort l'exe (courant pour les programmes Python empaquetés). Si ça arrive, ajoute-le aux exceptions.

---

## Où sont mes données ?

Tout est dans `%LOCALAPPDATA%\RobRunObsOverlay` (ouvre-le avec `Win + R`) :

- `stats_state.json` : tes compteurs
- `twitch_auth.json` : ta connexion Twitch mémorisée
- `nttm_auth.json` : ta liaison avec nttm.online (si tu l'as faite)

Le jeu écrit son log dans `%USERPROFILE%\AppData\LocalLow\Kefir\ROB RUN\Player.log`.

## Désinstaller

1. Dans la fenêtre, appuie sur **A** pour retirer le démarrage automatique (ou lance `RobRunObsOverlay.exe --no-autostart`).
2. Ferme l'app et supprime l'exe.
3. Supprime le dossier `%LOCALAPPDATA%\RobRunObsOverlay` si tu veux effacer tes stats.

---

## Options en ligne de commande

| Option | Effet |
|---|---|
| `--no-browser` | N'ouvre pas la page au lancement |
| `--autostart` / `--no-autostart` | Active / désactive le démarrage avec Windows |
| `--no-update` | Ne cherche pas de mise à jour |
| `--port 47821` | Choisit le port de départ |

---

## Contact

Un souci, une idée ? Discord : **zertok**
