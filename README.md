# Swivo

Ta manette PlayStation sur Windows, sans Steam : PS5 (DualSense, Edge) et PS4 (DualShock 4). Pensé pour Rocket League, utile partout.

## Ce qu'il fait

- **Branchement tout seul.** Allume la manette, elle marche. Bluetooth ou câble, et tu peux retirer le câble en pleine partie : le sans-fil prend le relais.
- **Une vraie interface de console.** Tout se pilote à la manette. Deux appuis sur PS l'ouvrent par-dessus le jeu, sur un fond un peu transparent ; deux appuis encore, et tu reprends la partie.
- **Tes jeux.** Swivo trouve tes jeux Steam, Epic, Xbox, Riot et Roblox, reprend ceux de [Kuro](https://github.com/Kurolauncher/kuro-launcher/releases) si tu l'as, et garde des réglages pour chaque jeu.
- **Associer sans câble.** La première fois, clique « Associer sans câble » et tiens PS et Create (Share sur PS4). Swivo fait le reste, sans passer par les réglages de Windows.
- **À deux.** Allume une deuxième manette : elle devient le joueur 2, avec sa couleur et, si tu veux, ses propres réglages. Si l'une s'éteint, sa place l'attend deux minutes.
- **Sticks.** Portée ronde, carrée, octogone ou dessinée à la main. Zone morte, courbe, mesure de l'usure.
- **Boutons et gâchettes.** Chaque bouton peut faire autre chose, avec une deuxième couche. Résistance, clic ou vibration dans les gâchettes.
- **Macros.** Enregistrées à la manette ou montées sur une frise.
- **Lumière.** Couleurs et dégradés animés, un par profil. Elle peut aussi battre avec le son du PC.
- **Le son dans les mains.** Les graves d'un jeu ou d'un film passent dans les poignées, au dosage que tu veux.
- **Mode cinéma.** La manette devient une télécommande : lecture, avance, volume, plein écran. La barre prend la couleur de l'image et l'écran reste allumé.
- **Partage.** Un profil entier tient dans un code à copier.
- **Le PC à la manette.** Une roue par-dessus l'écran (musique, volume, clips, fenêtres), tes clips NVIDIA à choisir et à regarder, tes salons vocaux Discord, la souris, un clavier à deux pouces, le vrai bouton micro.
- **Rocket League.** La lumière et les vibrations suivent le match. Un coach mesure tes flips : délai, direction, régularité. Il ne joue jamais à ta place. Quand tu fermes le jeu, tu vois ta session : matchs, buts, arrêts, clips.
- **À jour tout seul.** Swivo installe les nouvelles versions quand personne ne joue, et revient à l'ancienne si l'une ne marche pas.

## Installer

1. Installe le pilote [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/latest). Il crée la manette que les jeux voient.
2. Télécharge `Swivo.zip` dans la [dernière version](../../releases/latest), décompresse-le et lance `Swivo.exe`.
3. Ferme Steam, DS4Windows et DSX, puis allume ta manette.

Il faut Windows 10 ou 11, 64 bits. Le programme n'est pas signé : Windows affiche un avertissement au premier lancement.

## À savoir

- ViGEmBus fonctionne, mais son auteur [ne le met plus à jour depuis 2023](https://docs.nefarius.at/projects/ViGEm/End-of-Life/).
- Les jeux voient une manette PS4 virtuelle, ou Xbox au choix. Certains voient aussi la vraie et peuvent réagir en double.
- **Manettes PS4** : prises en charge par câble, en Bluetooth et avec l'adaptateur USB officiel, mais jamais essayées sur du vrai matériel. L'image à l'écran reste une manette PS5.
- **Deux manettes** : deux manettes PS5 sans fil se connectent ensemble, mais une vraie partie à deux reste à essayer. Elles se partagent le Bluetooth : pour le plus réactif, branches-en une. La souris, la roue et la lumière de match restent au joueur 1.
- **Manettes Xbox** : prises en charge, mais jamais essayées sur du vrai matériel. Par défaut le jeu les voit directement, sans les réglages de Swivo.
- Les macros sont coupées dans le profil Rocket League. Nous n'avons trouvé aucune règle officielle sur les macros en ligne : à toi de voir.
- La lumière de match demande la Stats API du jeu : dans `TAStatsAPI.ini`, `PacketSendRate` doit valoir 1 ou plus. Le jeu ne donne pas ton boost en match, donc Swivo non plus.
- Rocket League ne regarde les manettes qu'une fois chargé, vers 25 à 35 secondes sur notre PC. C'est normal.
- **Discord** : à relier une fois, avec ta propre application Discord, gratuite. Vérifié avec un faux Discord, pas encore avec le vrai.
- **Mode cinéma et son dans les mains** : tout neufs, pas encore essayés sur un vrai film avec une vraie manette.
- La roue et l'interface passent par-dessus un jeu en fenêtre ou sans bordure, pas en plein écran exclusif.
- Swivo ne va sur Internet que pour deux choses : demander à GitHub s'il existe une nouvelle version, ce qui se coupe dans les réglages, et Discord si tu le relies. Il ne transmet rien de toi ni de tes parties. Tes réglages sont dans `%APPDATA%\Swivo`.

## Droits

Swivo est gratuit. Cette page donne le programme, pas son code. Les bibliothèques qu'il utilise sont dans [LICENCES.md](LICENCES.md).

Projet indépendant, sans lien avec Sony, Microsoft ou Psyonix. DualSense, PlayStation, Xbox et Rocket League sont des marques de leurs propriétaires.
