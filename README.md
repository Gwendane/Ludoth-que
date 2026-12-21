<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Ludothèque</title>
<meta name="claude:search" content="Catalogue en français de jeux vidéo marquants de 1958 à 2026, classés par décennie, avec un résumé de chaque jeu. On peut chercher par titre, studio ou mot du résumé, et filtrer par époque, genre et plateforme. Aussi appelé encyclopédie ou histoire du jeu vidéo.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;600&family=Space+Grotesk:wght@500;700&display=swap">
<style>
/* Mise en page : en-tête avec recherche et filtres collants, puis frise de décennies, chaque décennie en grille de fiches. */
:root {
  --bg: #eef0f5;
  --surface: #ffffff;
  --ink: #161a26;
  --muted: #5b6377;
  --line: #d7dbe6;
  --accent: #2b4fd8;
  --accent-ink: #ffffff;
  --tag: #e3e8fb;
  --tag-ink: #1f3aa8;
  --font-display: "Space Grotesk", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SFMono-Regular", Menlo, monospace;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0f121b; --surface: #181d2a; --ink: #e8ebf4; --muted: #9aa3ba; --line: #2a3145;
    --accent: #7f9bff; --accent-ink: #0f121b; --tag: #232c4d; --tag-ink: #b9c7ff;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0f121b; --surface: #181d2a; --ink: #e8ebf4; --muted: #9aa3ba; --line: #2a3145;
  --accent: #7f9bff; --accent-ink: #0f121b; --tag: #232c4d; --tag-ink: #b9c7ff;
  color-scheme: dark;
}
* { box-sizing: border-box; }
body {
  background: var(--bg); color: var(--ink);
  font: 15px/1.55 var(--font-body);
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  padding-block: 0 4rem;
}
.wrap { max-width: 1180px; margin: 0 auto; }
header.top { padding-block: 2.5rem 1.25rem; }
h1 { font: 700 clamp(2.2rem, 6vw, 3.6rem)/1 var(--font-display); letter-spacing: -0.03em; margin: 0 0 .75rem; text-wrap: balance; }
.lede { max-width: 62ch; color: var(--muted); margin: 0; }
.bar {
  position: sticky; top: env(safe-area-inset-top, 0px); z-index: 5;
  background: var(--bg); padding-block: .75rem; border-bottom: 1px solid var(--line);
  display: grid; gap: .6rem;
}
body::before { content: ""; position: fixed; inset: 0 0 auto; height: env(safe-area-inset-top, 0px); z-index: 10; background: var(--bg); }
.row { display: flex; flex-wrap: wrap; gap: .5rem; align-items: center; }
.search { flex: 1 1 260px; min-width: 0; }
input[type="search"], select {
  font: inherit; color: var(--ink); background: var(--surface);
  border: 1px solid var(--line); border-radius: 6px; padding: .55rem .75rem; min-width: 0; width: 100%;
}
select { width: auto; flex: 0 1 190px; }
input:focus-visible, select:focus-visible, button:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.chips { display: flex; flex-wrap: wrap; gap: .4rem; }
.chip {
  font: 500 .85rem var(--font-body); color: var(--ink); background: transparent;
  border: 1px solid var(--line); border-radius: 999px; padding: .3rem .8rem; cursor: pointer;
}
.chip:hover { border-color: var(--accent); }
.chip[aria-pressed="true"] { background: var(--accent); color: var(--accent-ink); border-color: var(--accent); }
.btn-link { font: 500 .85rem var(--font-body); color: var(--accent); background: none; border: 0; cursor: pointer; padding: .3rem .4rem; }
.count { font: 400 .8rem var(--font-mono); color: var(--muted); }
section.era { padding-top: 2.25rem; }
.era-head { display: flex; align-items: baseline; gap: 1rem; border-bottom: 2px solid var(--ink); padding-bottom: .4rem; margin-bottom: 1rem; }
.era-head h2 { font: 700 2rem/1 var(--font-display); margin: 0; letter-spacing: -0.02em; }
.era-head span { font: 400 .8rem var(--font-mono); color: var(--muted); }
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 340px), 1fr)); gap: .85rem; }
article.game { background: var(--surface); border: 1px solid var(--line); border-radius: 8px; padding: 1rem 1.1rem 1.1rem; display: flex; flex-direction: column; gap: .5rem; min-width: 0; }
.meta { display: flex; justify-content: space-between; gap: .75rem; align-items: baseline; font-family: var(--font-mono); font-size: .8rem; color: var(--muted); }
.year { font-weight: 600; color: var(--accent); font-size: 1rem; }
.game h3 { font: 700 1.2rem/1.2 var(--font-display); margin: 0; letter-spacing: -0.01em; overflow-wrap: anywhere; }
.dev { color: var(--muted); font-size: .85rem; margin-top: -.25rem; }
.sum { margin: 0; }
.tags { display: flex; flex-wrap: wrap; gap: .35rem; margin-top: auto; padding-top: .35rem; }
.tag { font: 500 .72rem var(--font-body); background: var(--tag); color: var(--tag-ink); padding: .15rem .55rem; border-radius: 4px; }
.tag2 { background: transparent; color: var(--muted); border: 1px solid var(--line); }
.empty { padding: 4rem 0; text-align: center; color: var(--muted); }
footer { margin-top: 3rem; color: var(--muted); font-size: .85rem; max-width: 70ch; }
@media (prefers-reduced-motion: no-preference) { .chip, article.game { transition: border-color .15s, background .15s; } article.game:hover { border-color: var(--accent); } }
</style>

<div class="wrap">
  <header class="top">
    <h1>Ludothèque</h1>
    <p class="lede">Des jeux qui ont marqué l'histoire du jeu vidéo, de l'oscilloscope de 1958 aux sorties de 2026, avec les jeux de lancement des grandes consoles. Chaque fiche donne l'année, le studio, les plateformes d'origine et un résumé.</p>
  </header>

  <div class="bar">
    <div class="row">
      <div class="search"><input id="q" type="search" placeholder="Rechercher un titre, un studio, un mot du résumé" aria-label="Rechercher"></div>
      <select id="genre" aria-label="Genre"></select>
      <select id="plat" aria-label="Plateforme"></select>
      <select id="sort" aria-label="Ordre">
        <option value="asc">Du plus ancien</option>
        <option value="desc">Du plus récent</option>
        <option value="az">A à Z</option>
      </select>
    </div>
    <div class="row">
      <div class="chips" id="eras" role="group" aria-label="Époque"></div>
      <button class="btn-link" id="reset" type="button">Tout réinitialiser</button>
      <span class="count" id="count" aria-live="polite"></span>
    </div>
  </div>

  <main id="list"></main>

  <footer>
    Il existe plusieurs centaines de milliers de jeux vidéo, et une seule console en compte souvent des centaines. Cette sélection ne les recense pas tous : elle retient les jeux de lancement des principales machines, ceux qui ont lancé un genre ou une technique, et les grands succès. Les sorties de 2026 viennent de la liste des jeux de l'année sur Wikipédia. Les années sont celles de la première sortie commerciale ou, à défaut, de la première diffusion.
  </footer>
</div>

<script>
// [année, titre, studio, plateformes, genre, familles, résumé]
const D = [
[1958,"Tennis for Two","William Higinbotham","Oscilloscope","Sport","O","Une partie de tennis vue de côté sur un oscilloscope, montée pour les visiteurs d'un laboratoire américain. C'est l'un des tout premiers jeux vidéo."],
[1962,"Spacewar!","Steve Russell et collègues du MIT","PDP-1","Tir","O","Deux vaisseaux se tirent dessus autour d'une étoile dont la gravité les attire. Diffusé entre universités, il a fait naître une génération de programmeurs."],
[1971,"Computer Space","Nutting Associates","Arcade","Tir","A","Première borne d'arcade commerciale : on pilote une fusée contre des soucoupes volantes. Trop difficile à prendre en main, il reste un échec commercial."],
[1972,"Pong","Atari","Arcade","Sport","A","Deux raquettes et une balle. Ce tennis de table minimaliste devient le premier grand succès commercial du jeu vidéo et fonde Atari."],
[1974,"Maze War","Steve Colley, Greg Thompson, Howard Palmer","Imlac PDS-1","Tir","O","On se déplace dans un labyrinthe en vue subjective et on tire sur les autres joueurs reliés en réseau. Un ancêtre du jeu de tir à la première personne."],
[1975,"Gun Fight","Taito / Midway","Arcade","Tir","A","Deux cow-boys s'affrontent derrière des cactus. C'est l'un des premiers jeux d'arcade à utiliser un microprocesseur."],
[1976,"Breakout","Atari","Arcade","Réflexion","A","Une balle fait disparaître un mur de briques que l'on détruit avec une raquette. Steve Jobs et Steve Wozniak ont travaillé sur sa conception."],
[1976,"Colossal Cave Adventure","Will Crowther, Don Woods","PDP-10","Aventure","O","Fiction interactive en texte : on explore une grotte en tapant des commandes comme « aller nord ». Il a donné son nom et ses codes au genre de l'aventure."],
[1978,"Space Invaders","Taito","Arcade","Tir","A","Des rangées d'extraterrestres descendent vers le joueur, qui les abat avec un canon mobile. Son succès a provoqué une pénurie de pièces de monnaie au Japon, selon la légende."],
[1979,"Asteroids","Atari","Arcade","Tir","A","Un petit vaisseau détruit des rochers qui se divisent en morceaux plus petits. Graphismes vectoriels, inertie et dérive caractérisent le jeu."],
[1979,"Adventure","Warren Robinett (Atari)","Atari 2600","Aventure","O","Un carré doit rapporter un calice dans un château en évitant des dragons. Il contient le premier « œuf de Pâques » caché connu : le nom de son auteur dans une pièce secrète."],
[1980,"Pac-Man","Namco","Arcade","Action","A","Un disque jaune mange des points dans un labyrinthe en fuyant quatre fantômes. Un des personnages les plus reconnus de la culture populaire."],
[1980,"Rogue","Michael Toy, Glenn Wichman, Ken Arnold","Unix","RPG","O","Un aventurier explore des donjons générés au hasard, en mode texte, sans possibilité de retour en arrière après la mort. Il a donné son nom au genre « roguelike »."],
[1980,"Zork","Infocom","PC","Aventure","PC","Une grande aventure textuelle dans un souterrain empire rempli de trésors et de dangers, célèbre pour son analyseur de phrases et son humour."],
[1981,"Donkey Kong","Nintendo","Arcade","Plateforme","A","Un charpentier doit grimper des échafaudages en évitant des tonneaux lancés par un gorille pour sauver une jeune femme. Première apparition de Mario, alors appelé Jumpman."],
[1981,"Frogger","Konami / Sega","Arcade","Action","A","Il faut faire traverser une route très fréquentée puis une rivière à une grenouille. Le principe est simple et la tension monte à chaque niveau."],
[1981,"Wizardry","Sir-Tech","Apple II","RPG","PC","Un groupe d'aventuriers descend dans un donjon en vue subjective, case par case. Il a défini le jeu de rôle sur ordinateur à la façon de Donjons & Dragons."],
[1982,"Pole Position","Namco","Arcade","Course","A","Une course de Formule 1 avec qualification chronométrée, vue de derrière la voiture. Elle a fixé la grammaire du jeu de course en arcade."],
[1984,"Tetris","Alexey Pajitnov","Electronika 60","Réflexion","PC,N","Des pièces géométriques tombent et il faut les ranger pour former des lignes complètes. Créé en Union soviétique, il devient l'un des jeux les plus vendus de tous les temps."],
[1984,"Elite","David Braben, Ian Bell","BBC Micro, ZX Spectrum","Simulation","PC","Un pilote commerce, combat et explore des centaines de systèmes stellaires en 3D filaire. Un des premiers vrais mondes ouverts."],
[1985,"Super Mario Bros.","Nintendo","NES","Plateforme","N","Mario traverse huit mondes pour sauver la princesse. Défilement fluide, contrôles précis : il a relancé le marché des consoles après le krach de 1983."],
[1986,"The Legend of Zelda","Nintendo","NES","Aventure","N","Link explore un vaste royaume sans consigne imposée, trouve des objets et traverse des donjons. Une cartouche à pile pour sauvegarder la partie."],
[1986,"Dragon Quest","Chunsoft / Enix","NES","RPG","N","Un héros affronte le Seigneur Dragon, avec des combats au tour par tour simples d'accès. Il a installé le jeu de rôle au Japon."],
[1986,"Metroid","Nintendo","NES","Action-aventure","N","Samus Aran explore une planète labyrinthe en débloquant des capacités qui ouvrent de nouveaux passages. Il a donné son nom au genre « metroidvania »."],
[1986,"Out Run","Sega","Arcade","Course","A","Une Ferrari décapotable file le long de routes de bord de mer, avec le choix des embranchements. Le style et la musique comptent autant que la vitesse."],
[1986,"Castlevania","Konami","NES","Action","N","Simon Belmont affronte Dracula dans son château à coups de fouet. L'ambiance gothique et la difficulté en font un classique."],
[1987,"Final Fantasy","Square","NES","RPG","N","Quatre guerriers de la lumière partent rétablir l'équilibre des cristaux. Le jeu est resté en vie pour Square, au bord de la faillite à l'époque."],
[1987,"Mega Man","Capcom","NES","Plateforme","N","Un petit robot choisit l'ordre des niveaux et gagne les armes des boss qu'il bat. Une structure à la fois libre et exigeante."],
[1987,"Street Fighter","Capcom","Arcade","Combat","A","Deux combattants s'affrontent en duel, avec des coups spéciaux à exécuter par des mouvements de manette. Il pose les bases de la série."],
[1988,"Super Mario Bros. 3","Nintendo","NES","Plateforme","N","Une carte du monde, des costumes aux pouvoirs variés et des niveaux très inventifs. Pour beaucoup, l'un des sommets de la NES."],
[1989,"SimCity","Maxis","PC, Mac","Simulation","PC","Le joueur est maire et construit une ville : routes, quartiers, impôts, catastrophes. Il n'y a ni victoire ni défaite imposées."],
[1989,"Prince of Persia","Jordan Mechner","Apple II","Plateforme","PC","Un prince doit sauver une princesse en soixante minutes dans un palais piégé. L'animation, tirée d'images filmées de personnes réelles, était remarquable."],
[1990,"Super Mario World","Nintendo","Super Nintendo","Plateforme","N","Mario voyage sur l'île des dinosaures avec Yoshi, qui avale les ennemis. Jeu de lancement de la Super Nintendo."],
[1991,"Sonic the Hedgehog","Sega","Mega Drive","Plateforme","G","Un hérisson bleu parcourt des niveaux à grande vitesse, avec boucles et ressorts. La réponse de Sega à Mario."],
[1991,"Street Fighter II","Capcom","Arcade","Combat","A","Huit combattants aux styles très différents et des combos qui se déclenchent par enchaînement de touches. Il lance l'âge d'or du jeu de combat."],
[1991,"Civilization","Sid Meier / MicroProse","PC","Stratégie","PC","On mène un peuple de la préhistoire à la conquête spatiale, tour par tour, en gérant villes, technologies et diplomatie."],
[1991,"The Legend of Zelda: A Link to the Past","Nintendo","Super Nintendo","Aventure","N","Link passe entre deux mondes, le monde de la lumière et celui des ténèbres, pour vaincre Ganon. Il a fixé la formule de la série."],
[1991,"Another World","Éric Chahi / Delphine Software","Amiga, Atari ST, PC","Plateforme","PC","Un physicien est projeté sur une planète hostile. Mise en scène cinématographique sans texte ni interface, entièrement en polygones, créée presque seul par un Français."],
[1991,"Lemmings","DMA Design","Amiga","Réflexion","PC","Des dizaines de petites créatures marchent tout droit vers le danger. Le joueur leur assigne des rôles pour les mener jusqu'à la sortie."],
[1992,"Alone in the Dark","Infogrames","PC","Horreur","PC","Un détective ou une nièce explorent un manoir hanté, avec des personnages en 3D sur des décors fixes. Il est considéré comme le père du survival horror, créé par une équipe de Lyon."],
[1992,"Wolfenstein 3D","id Software","PC","Tir","PC","Un soldat s'évade d'un château nazi en tirant sur les gardes en vue subjective. Il popularise le jeu de tir à la première personne."],
[1992,"Super Mario Kart","Nintendo","Super Nintendo","Course","N","Les personnages de Mario s'affrontent en karts, avec des carapaces et des peaux de banane pour gêner les rivaux. Il a donné naissance au genre kart-racing."],
[1992,"Mortal Kombat","Midway","Arcade","Combat","A","Un combat à mort avec des personnages numérisés d'après des acteurs et des coups d'achèvement très sanglants, qui ont provoqué un débat aux États-Unis."],
[1992,"Dune II","Westwood Studios","PC, Amiga","Stratégie","PC","On récolte l'épice, on construit une base et on commande des armées en temps réel. Il a posé les bases de la stratégie en temps réel moderne."],
[1993,"Doom","id Software","PC","Tir","PC","Un marine affronte des démons sur Mars. Rapide, violent, modifiable par les joueurs et jouable en réseau, il définit le jeu de tir pour une décennie."],
[1993,"Myst","Cyan","Mac, PC","Aventure","PC","On explore seul une île mystérieuse en résolvant des énigmes, sans texte ni combat. Pendant des années, c'est le jeu pour PC le plus vendu."],
[1994,"Warcraft: Orcs & Humans","Blizzard","PC","Stratégie","PC","Humains et orcs se disputent un royaume en temps réel. Premier jeu de la série qui mènera à World of Warcraft."],
[1994,"Donkey Kong Country","Rare","Super Nintendo","Plateforme","N","Un gorille et son neveu récupèrent leurs bananes. Les graphismes, précalculés en 3D, étonnent sur une console 16 bits."],
[1994,"Little Big Adventure","Adeline Software","PC","Aventure","PC","Twinsen, enfermé par un dictateur, s'évade et soulève son monde. Un univers coloré en 3D isométrique, conçu à Lyon."],
[1994,"Final Fantasy VI","Square","Super Nintendo","RPG","N","Une troupe de personnages disparates s'oppose à un empire. Il est connu pour son récit choral et son méchant, Kefka."],
[1995,"Chrono Trigger","Square","Super Nintendo","RPG","N","Un adolescent voyage à travers les époques pour empêcher la fin du monde. Plusieurs fins différentes et un système de combat inventif."],
[1995,"Command & Conquer","Westwood Studios","PC","Stratégie","PC","Deux factions, la GDI et le Nod, s'affrontent en temps réel, avec des cinématiques en vidéo. Il a rendu la stratégie en temps réel populaire."],
[1995,"Rayman","Ubisoft","PC, PlayStation, Saturn","Plateforme","PC,S","Un personnage sans bras ni jambes libère son monde coloré de Mr Dark. L'animation dessinée à la main a marqué les esprits."],
[1995,"Tekken","Namco","Arcade, PlayStation","Combat","A,S","Un tournoi de combat en 3D où chaque bouton correspond à un membre du personnage. Un classique du jeu de combat en 3D."],
[1996,"Super Mario 64","Nintendo","Nintendo 64","Plateforme","N","Mario explore des mondes en 3D à travers les tableaux d'un château. Il a défini la caméra et les contrôles du jeu de plateforme en 3D."],
[1996,"Quake","id Software","PC","Tir","PC","Un monstre-labyrinthe en vraie 3D avec mode multijoueur en ligne. Il a lancé la mode des jeux de tir en réseau et des mods."],
[1996,"Tomb Raider","Core Design","PlayStation, Saturn, PC","Action-aventure","S,G,PC","Lara Croft explore des tombeaux en 3D, entre escalade, énigmes et pistolets. Elle est devenue une icône du jeu vidéo."],
[1996,"Resident Evil","Capcom","PlayStation","Horreur","S","Une équipe de policiers est piégée dans un manoir rempli de zombies, avec peu de munitions. Il donne son nom au « survival horror »."],
[1996,"Pokémon Rouge et Vert","Game Freak","Game Boy","RPG","N","On capture des créatures et on les entraîne pour devenir maître. Il y a deux versions, qui obligent les joueurs à échanger entre eux."],
[1996,"Diablo","Blizzard North","PC","RPG","PC","Un héros descend dans les profondeurs sous une ville pour tuer le démon Diablo. Un jeu de rôle d'action, avec des donjons aléatoires et un butin à collectionner."],
[1997,"Final Fantasy VII","Square","PlayStation","RPG","S","Un ancien soldat s'oppose à une entreprise qui épuise l'énergie de la planète. Il a fait connaître le jeu de rôle japonais au grand public occidental."],
[1997,"Age of Empires","Ensemble Studios","PC","Stratégie","PC","On fait évoluer une civilisation de l'âge de pierre à l'âge du fer, avec récolte, construction et combats en temps réel."],
[1997,"GoldenEye 007","Rare","Nintendo 64","Tir","N","Un jeu de tir tiré du film de James Bond, avec des missions à objectifs variés. Son mode multijoueur à quatre en écran partagé a marqué les consoles."],
[1997,"Gran Turismo","Polyphony Digital","PlayStation","Course","S","Un simulateur de conduite avec des centaines de voiture réelles à acheter, régler et faire courir. Un jeu qui vise le réalisme."],
[1997,"Fallout","Interplay","PC","RPG","PC","Un habitant d'un abri antiatomique part chercher une pièce de rechange dans un monde ravagé par la guerre nucléaire. Choix et conséquences, dans une ambiance des années 1950."],
[1998,"The Legend of Zelda: Ocarina of Time","Nintendo","Nintendo 64","Aventure","N","Link voyage entre l'enfance et l'âge adulte pour arrêter Ganondorf. Le système de visée verrouillée a servi de modèle aux jeux en 3D."],
[1998,"Half-Life","Valve","PC","Tir","PC","Un scientifique survit à une catastrophe dans un laboratoire secret. L'histoire se raconte sans coupure, sans changer de point de vue."],
[1998,"Metal Gear Solid","Konami","PlayStation","Infiltration","S","Solid Snake s'infiltre dans une base pour empêcher une menace nucléaire. Mise en scène cinématographique, et un jeu qui s'adresse parfois directement au joueur."],
[1998,"StarCraft","Blizzard","PC","Stratégie","PC","Trois espèces très différentes, les Terrans, les Zergs et les Protoss, s'affrontent en temps réel. Il est devenu un sport électronique en Corée du Sud."],
[1998,"Baldur's Gate","BioWare","PC","RPG","PC","Un orphelin élevé dans une forteresse découvre ses origines divines, dans l'univers de Donjons & Dragons. Il a relancé le jeu de rôle occidental."],
[1998,"Dance Dance Revolution","Konami","Arcade","Rythme","A","Il faut poser les pieds sur des flèches au sol au rythme de la musique. Un genre de jeu physique, devenu populaire en salle."],
[1999,"Counter-Strike","Minh Le, Jess Cliffe","PC","Tir","PC","Terroristes contre forces antiterroristes, sans réapparition en cours de manche. Au départ un mod de Half-Life, il a donné lieu à une grande scène compétitive."],
[1999,"EverQuest","Sony Online Entertainment","PC","RPG","PC","Un monde persistant en 3D partagé par des milliers de joueurs. Il a ouvert la voie aux grands jeux de rôle en ligne."],
[1999,"Super Smash Bros.","HAL Laboratory","Nintendo 64","Combat","N","Les personnages de Nintendo s'affrontent, et il s'agit de pousser l'adversaire hors de l'arène plutôt que de baisser sa vie."],
[1999,"Silent Hill","Konami","PlayStation","Horreur","S","Un père cherche sa fille dans une ville plongée dans le brouillard. La peur vient de l'angoisse et du psychologique plus que des monstres."],
[2000,"The Sims","Maxis","PC","Simulation","PC","On dirige la vie quotidienne de personnages : travail, relations, besoins et maison. Un des jeux sur PC les plus vendus."],
[2000,"Deus Ex","Ion Storm","PC","RPG","PC","Un agent augmenté enquête sur un complot mondial. Chaque mission se résout de plusieurs façons : force, discrétion ou piratage."],
[2001,"Grand Theft Auto III","Rockstar North","PlayStation 2","Action","S","Un criminel évolue librement dans une ville entière en 3D, à pied ou en voiture. Il a imposé le modèle du monde ouvert."],
[2001,"Halo: Combat Evolved","Bungie","Xbox","Tir","X","Le Master Chief affronte des extraterrestres sur un anneau artificiel. Un jeu de tir pensé pour la manette, vendeur de la première Xbox."],
[2001,"Ico","Team Ico","PlayStation 2","Aventure","S","Un garçon aux cornes doit guider une princesse hors d'un château. Peu de dialogues, une atmosphère unique et un lien qui passe par le geste de lui tenir la main."],
[2001,"Final Fantasy X","Square","PlayStation 2","RPG","S","Tidus se retrouve dans le monde de Spira et accompagne une invocatrice en pèlerinage. Premier épisode avec voix et en 3D complète."],
[2003,"Star Wars: Knights of the Old Republic","BioWare","Xbox, PC","RPG","X,PC","Quatre mille ans avant les films, le joueur devient Jedi ou Sith selon ses choix. Un jeu de rôle avec une histoire très marquante."],
[2003,"Call of Duty","Infinity Ward","PC","Tir","PC","Un jeu de tir sur la Seconde Guerre mondiale qui suit plusieurs soldats alliés. Il a lancé une série qui domine le marché."],
[2003,"Prince of Persia: Les Sables du temps","Ubisoft Montréal","PS2, Xbox, GameCube, PC","Action-aventure","S,X,N,PC","Le prince peut remonter le temps de quelques secondes pour corriger une erreur. Acrobaties et combats fluides dans un palais."],
[2004,"World of Warcraft","Blizzard","PC","RPG","PC","Un monde en ligne persistant où l'on joue avec des milliers d'autres personnes. Il est devenu le jeu de rôle en ligne le plus populaire de son époque."],
[2004,"Half-Life 2","Valve","PC","Tir","PC","Gordon Freeman revient dans une Terre occupée. Son moteur physique, avec le pistolet à gravité, a fait date."],
[2004,"Grand Theft Auto: San Andreas","Rockstar North","PlayStation 2","Action","S","Une grande carte avec trois villes et une campagne rurale, qui retrace le parcours d'un jeune criminel dans les années 1990."],
[2004,"Dofus","Ankama","PC","RPG","PC","Un jeu de rôle en ligne au tour par tour, au style de dessin animé, créé à Roubaix. Il a un public francophone très fidèle."],
[2005,"Shadow of the Colossus","Team Ico","PlayStation 2","Action-aventure","S","Un jeune homme part tuer seize géants pour ressusciter une jeune fille. Chaque géant est un puzzle à escalader."],
[2005,"Resident Evil 4","Capcom","GameCube","Horreur","N","Une caméra par-dessus l'épaule remplace les vues fixes. Il transforme la série en un jeu d'action tendu et a influencé tous les jeux de tir à la troisième personne."],
[2005,"God of War","Santa Monica Studio","PlayStation 2","Action","S","Kratos, un Spartiate, se rebelle contre les dieux de la mythologie grecque. Combats spectaculaires, avec des chaînes en guise d'armes."],
[2005,"Guitar Hero","Harmonix","PlayStation 2","Rythme","S","On joue des classiques du rock avec une guitare en plastique. Il a rendu populaire le jeu musical en famille."],
[2006,"Wii Sports","Nintendo","Wii","Sport","N","Tennis, bowling, golf : on joue avec la manette comme avec une raquette. Fourni avec la console, il a séduit des joueurs qui n'avaient jamais joué."],
[2006,"Gears of War","Epic Games","Xbox 360","Tir","X","Des soldats affrontent des créatures souterraines en se mettant à couvert derrière des murs. Il a installé le tir à couvert comme standard."],
[2006,"Dwarf Fortress","Tarn Adams","PC","Simulation","PC","On dirige une colonie de nains dans un monde généré, avec une simulation très poussée, en caractères texte. Culte, malgré une interface difficile."],
[2007,"BioShock","Irrational Games","Xbox 360, PC","Tir","X,PC","Dans la cité sous-marine de Rapture, un survivant découvre les restes d'une utopie. Un jeu de tir à l'histoire riche en idées."],
[2007,"Portal","Valve","PC, Xbox 360","Réflexion","PC,X","Un pistolet crée deux portails reliés entre eux. Les énigmes sont guidées par une intelligence artificielle sarcastique, GLaDOS."],
[2007,"Assassin's Creed","Ubisoft Montréal","PS3, Xbox 360, PC","Action-aventure","S,X,PC","Un assassin de la Troisième Croisade escalade des villes entières. Le héros est en réalité un homme du présent qui revit ses souvenirs."],
[2007,"Call of Duty 4: Modern Warfare","Infinity Ward","PS3, Xbox 360, PC","Tir","S,X,PC","La série passe à la guerre moderne. Sa campagne en cinéma et son multijoueur avec niveaux à débloquer font école."],
[2008,"Braid","Jonathan Blow","Xbox 360","Plateforme","X","Tim cherche une princesse et peut remonter le temps. Chaque monde modifie les règles du temps, une des références du jeu indépendant."],
[2009,"League of Legends","Riot Games","PC","MOBA","PC","Deux équipes de cinq champions s'affrontent pour détruire la base adverse. Gratuit, il est devenu un des jeux de sport électronique les plus suivis."],
[2009,"Demon's Souls","FromSoftware","PlayStation 3","RPG","S","Un jeu d'action et de rôle exigeant, où la mort est fréquente et où il faut apprendre des ennemis. Il est à l'origine du genre « souls-like »."],
[2010,"Red Dead Redemption","Rockstar San Diego","PS3, Xbox 360","Action","S,X","Un ancien hors-la-loi, John Marston, traque ses anciens complices dans l'Ouest américain à la fin de l'époque des cow-boys."],
[2010,"Mass Effect 2","BioWare","Xbox 360, PC","RPG","X,PC","Le commandant Shepard rassemble une équipe pour une mission suicide. Les choix du premier épisode ont des conséquences."],
[2011,"Minecraft","Mojang","PC","Bac à sable","PC","On construit et on creuse un monde fait de cubes. Il n'y a pas de but imposé : il s'est vendu à plus de 300 millions d'exemplaires."],
[2011,"The Elder Scrolls V: Skyrim","Bethesda Game Studios","PC, PS3, Xbox 360","RPG","PC,S,X","Un monde ouvert nordique où l'on peut devenir qui l'on veut, tuer des dragons ou suivre une guilde. Nombreux mods."],
[2011,"Dark Souls","FromSoftware","PS3, Xbox 360, PC","RPG","S,X,PC","Un monde relié, difficile et mystérieux où il faut deviner l'histoire à partir de petits indices. Il a confirmé le succès du genre."],
[2012,"Journey","thatgamecompany","PlayStation 3","Aventure","S","Un voyageur en tunique marche vers une montagne dans le désert, parfois accompagné d'un joueur inconnu avec qui on ne peut pas parler."],
[2012,"The Walking Dead","Telltale Games","PC, PS3, Xbox 360","Aventure","PC,S,X","Une série d'épisodes où l'on guide Lee et la jeune Clementine dans un monde envahi par les zombies. Les choix ont des conséquences."],
[2013,"Grand Theft Auto V","Rockstar North","PS3, Xbox 360","Action","S,X","Trois criminels à Los Santos, avec des braquages à planifier et un monde en ligne très durable. Un des jeux les plus rentables."],
[2013,"The Last of Us","Naughty Dog","PlayStation 3","Action-aventure","S","Un survivant escorte une adolescente à travers des États-Unis dévastés par une infection. Récit émouvant, centré sur la relation entre les deux."],
[2013,"Papers, Please","Lucas Pope","PC","Simulation","PC","Un douanier d'un pays fictif contrôle les papiers des voyageurs et doit gagner de quoi nourrir sa famille. Des choix moraux difficiles."],
[2014,"Monument Valley","ustwo games","Mobile","Réflexion","M","Une princesse silencieuse traverse des architectures impossibles, inspirées d'Escher. Un jeu de réflexion, à jouer au doigt."],
[2015,"The Witcher 3: Wild Hunt","CD Projekt RED","PC, PS4, Xbox One","RPG","PC,S,X","Geralt cherche sa fille adoptive dans un grand monde ouvert. Les quêtes annexes ont autant de profondeur que l'histoire principale."],
[2015,"Undertale","Toby Fox","PC","RPG","PC","Un enfant tombe dans le monde souterrain des monstres. On peut finir le jeu sans tuer personne, et le jeu s'en souvient."],
[2015,"Rocket League","Psyonix","PC, PS4","Sport","PC,S","Du football joué avec des voitures. Des matchs courts et un contrôle précis."],
[2015,"Life is Strange","Dontnod Entertainment","PC, PS4, Xbox One","Aventure","PC,S,X","Une étudiante découvre qu'elle peut remonter le temps. Une histoire d'amitié et de disparition, faite par un studio parisien."],
[2016,"Overwatch","Blizzard","PC, PS4, Xbox One","Tir","PC,S,X","Un jeu de tir par équipes avec des héros aux capacités différentes. Les personnages variés ont contribué à son succès."],
[2016,"Pokémon GO","Niantic","Mobile","Aventure","M","On se promène dans la vraie ville pour attraper des Pokémon avec son téléphone. Il a poussé des millions de joueurs à sortir."],
[2016,"Stardew Valley","ConcernedApe","PC","Simulation","PC","Un citadin hérite d'une ferme et la remet en état : cultures, pêche, mines et relations avec les habitants. Presque entièrement fait par un seul développeur."],
[2017,"The Legend of Zelda: Breath of the Wild","Nintendo EPD","Switch","Aventure","N","Link se réveille dans un Hyrule ouvert, où l'on peut grimper partout et aller où l'on veut. Il a relancé le monde ouvert."],
[2017,"Fortnite","Epic Games","PC, consoles, mobile","Tir","PC,S,X,N,M","Cent joueurs sur une île, le dernier survivant gagne. On construit des murs et des tours en pleine partie. Gratuit, il est devenu un phénomène culturel."],
[2017,"Hollow Knight","Team Cherry","PC","Action-aventure","PC","Un petit chevalier explore un royaume d'insectes en ruine. Un grand monde en 2D, dessiné à la main."],
[2018,"Red Dead Redemption 2","Rockstar Games","PS4, Xbox One","Action","S,X","Arthur Morgan et la bande de Van der Linde fuient la loi à la fin de l'Ouest. Une simulation très détaillée du monde."],
[2018,"God of War","Santa Monica Studio","PlayStation 4","Action-aventure","S","Kratos, désormais père, voyage dans le monde nordique avec son fils. Un seul plan-séquence, sans coupure de caméra."],
[2018,"Celeste","Maddy Makes Games","PC, Switch","Plateforme","PC,N","Madeline escalade une montagne pour affronter ses doutes. Un jeu de plateforme précis, avec un mode d'assistance réglable."],
[2018,"Return of the Obra Dinn","Lucas Pope","PC","Réflexion","PC","Un assureur doit découvrir le nom et la mort de soixante personnes à bord d'un navire à l'abandon, en observant des scènes figées."],
[2019,"Disco Elysium","ZA/UM","PC","RPG","PC","Un détective amnésique enquête sur un meurtre. Pas de combat : les compétences sont des voix dans sa tête qui discutent entre elles."],
[2019,"Outer Wilds","Mobius Digital","PC, PS4, Xbox One","Aventure","PC,S,X","Une boucle de vingt-deux minutes avant que le soleil n'explose. On explore un système solaire pour comprendre pourquoi, sans amélioration de personnage."],
[2019,"Apex Legends","Respawn Entertainment","PC, PS4, Xbox One","Tir","PC,S,X","Un jeu de tir par équipes de trois, avec des personnages aux capacités propres. Il a séduit par la fluidité de ses déplacements."],
[2020,"Hades","Supergiant Games","PC, Switch","Action","PC,N","Zagreus essaie de s'échapper des Enfers, et chaque tentative est un nouvel essai avec des dialogues qui évoluent. Un roguelike au récit soigné."],
[2020,"Animal Crossing: New Horizons","Nintendo","Switch","Simulation","N","On construit sa vie sur une île déserte au rythme des saisons réelles. Il est sorti au début des confinements, et a eu un immense succès."],
[2020,"Half-Life: Alyx","Valve","PC (réalité virtuelle)","Tir","PC","Retour de la série en réalité virtuelle. On manipule les objets avec ses mains, ce qui change la façon de jouer."],
[2021,"It Takes Two","Hazelight Studios","PC, PS4, PS5, Xbox One, Xbox Series","Aventure","PC,S,X","Un couple en crise, transformé en poupées, doit coopérer pour retrouver sa forme. Ce jeu se joue uniquement à deux."],
[2022,"Elden Ring","FromSoftware","PC, PS4, PS5, Xbox One, Xbox Series","RPG","PC,S,X","Un monde ouvert imaginé avec George R. R. Martin, où l'on affronte des demi-dieux. Une difficulté habituelle de FromSoftware, avec plus de liberté."],
[2022,"God of War Ragnarök","Santa Monica Studio","PS4, PS5","Action-aventure","S","Kratos et Atreus font face à la fin du monde dans la mythologie nordique. Une suite plus grande, plus dramatique."],
[2022,"Vampire Survivors","poncle","PC","Action","PC","Un seul personnage affronte des milliers d'ennemis. Les armes se déclenchent toutes seules : le choix est dans les améliorations."],
[2023,"Baldur's Gate 3","Larian Studios","PC, PS5","RPG","PC,S","Une aventure de Donjons & Dragons, avec des choix qui ont de vraies conséquences, en solo ou en coopération. Il a remporté de nombreux prix."],
[2023,"The Legend of Zelda: Tears of the Kingdom","Nintendo EPD","Switch","Aventure","N","Link construit des véhicules et des machines avec des objets collés ensemble. Une suite qui ajoute le ciel et les sous-sols."],
[2023,"Super Mario Bros. Wonder","Nintendo","Switch","Plateforme","N","Une fleur transforme chaque niveau de façon surprenante. Retour du Mario en 2D, plein d'inventions."],
[2024,"Balatro","LocalThunk","PC, consoles, mobile","Réflexion","PC,S,X,N,M","Un jeu de roguelike construit autour du poker, où des cartes spéciales modifient les règles des mains. Il s'est imposé comme un succès inattendu."],
[2024,"Helldivers 2","Arrowhead Game Studios","PC, PS5","Tir","PC,S","Une coopération à quatre, avec tirs amis possibles, pour défendre la démocratie dans la galaxie. Les joueurs se partagent une guerre commune."],
[2024,"Astro Bot","Team Asobi","PlayStation 5","Plateforme","S","Un petit robot traverse des niveaux pleins de références à l'histoire de PlayStation. Il exploite les fonctions de la manette DualSense."],
[2024,"Black Myth: Wukong","Game Science","PC, PS5","Action","PC,S","Le Roi Singe de la légende chinoise du Voyage en Occident, dans un jeu d'action exigeant. Sorti de Chine, avec beaucoup de succès."],
[2025,"Clair Obscur: Expedition 33","Sandfall Interactive","PC, PS5, Xbox Series","RPG","PC,S,X","Chaque année, la Peintresse efface les habitants d'un certain âge. Une expédition tente de la tuer. Jeu de rôle au tour par tour, avec une action en temps réel, d'un studio français."],
[2025,"Hollow Knight: Silksong","Team Cherry","PC, Switch, Switch 2, PS4, PS5, Xbox One, Xbox Series","Action-aventure","PC,S,X,N","Hornet explore un nouveau royaume, plus vertical et plus difficile. Suite très attendue du jeu de 2017."],
[1972,"Odyssey : Table Tennis","Magnavox","Magnavox Odyssey","Sport","O","Sur la première console de salon, on déplace deux carrés lumineux pour renvoyer une balle. Des feuilles transparentes à coller sur la télévision servent de décor.","Jeu de lancement"],
[1977,"Combat","Atari","Atari 2600","Tir","O","Deux chars ou deux avions s'affrontent. Livré avec la console, il a été le premier jeu de nombreux joueurs.","Jeu de lancement"],
[1981,"Astrosmash","Mattel Electronics","Intellivision","Tir","O","Des météorites et des bombes tombent du ciel et il faut les abattre avec un canon mobile. L'un des jeux les plus populaires de l'Intellivision."],
[1982,"Mine Storm","GCE","Vectrex","Tir","O","Jeu intégré à la console Vectrex, en graphismes vectoriels. Il reprend le principe d'Asteroids avec des mines flottantes.","Jeu de lancement"],
[1983,"Manic Miner","Matthew Smith","ZX Spectrum","Plateforme","O","Willy descend dans une mine et ramasse des clés dans vingt cavernes. L'un des jeux les plus célèbres de la scène britannique des micro-ordinateurs."],
[1984,"Duck Hunt","Nintendo","NES","Tir","N","On vise des canards à l'écran avec un pistolet optique, sous le regard d'un chien moqueur. Livré avec la NES en Occident.","Jeu de lancement"],
[1984,"Excitebike","Nintendo","NES","Course","N","Une course de motocross en défilement latéral, avec un éditeur de circuits pour créer ses propres pistes.","Jeu de lancement"],
[1986,"Alex Kidd in Miracle World","Sega","Master System","Plateforme","G","Un garçon aux grandes oreilles libère une cité en affrontant ses ennemis au pierre-feuille-ciseaux. Il était intégré à la Master System dans plusieurs pays."],
[1987,"Phantasy Star","Sega","Master System","RPG","G","Alis part venger son frère à travers plusieurs planètes, avec des donjons en 3D. L'un des premiers jeux de rôle marquants sur une console Sega."],
[1987,"Metal Gear","Konami","MSX2","Infiltration","O","Solid Snake infiltre la forteresse d'Outer Heaven en évitant d'être vu. Il est à l'origine du genre infiltration."],
[1987,"Dungeon Master","FTL Games","Atari ST","RPG","O","Un groupe d'aventuriers explore des souterrains en vue subjective et en temps réel, en pensant aussi à manger et à dormir. Sorti d'abord sur Atari ST."],
[1988,"Altered Beast","Sega","Mega Drive","Action","G","Un guerrier ressuscité se transforme en bêtes pour affronter des monstres. Livré avec la console aux États-Unis."],
[1989,"Super Mario Land","Nintendo","Game Boy","Plateforme","N","Mario sauve la princesse Daisy dans des niveaux courts, adaptés à l'écran monochrome. Sorti avec la Game Boy.","Jeu de lancement"],
[1989,"Populous","Bullfrog Productions","Amiga, PC","Stratégie","PC","On joue un dieu qui modifie le terrain pour que son peuple prospère et écrase celui du dieu rival. Il est considéré comme le premier « jeu de dieu »."],
[1989,"Bonk's Adventure","Red Company / Hudson Soft","PC Engine","Plateforme","O","Un homme des cavernes à grosse tête donne des coups de boule aux dinosaures. La mascotte de la PC Engine."],
[1990,"Magician Lord","Alpha Denshi / SNK","Neo Geo","Plateforme","O","Un magicien se transforme en créatures aux pouvoirs différents. Jeu de lancement de la Neo Geo.","Jeu de lancement"],
[1990,"F-Zero","Nintendo","Super Nintendo","Course","N","Des vaisseaux filent à grande vitesse sur des circuits suspendus, avec un effet de rotation propre à la console. Jeu de lancement de la Super Nintendo.","Jeu de lancement"],
[1990,"Columns","Sega","Game Gear, Mega Drive","Réflexion","G","Des colonnes de trois joyaux tombent et il faut les aligner par couleur. Jeu de lancement de la Game Gear au Japon.","Jeu de lancement"],
[1992,"Streets of Rage 2","Sega","Mega Drive","Action","G","Des justiciers nettoient la ville à coups de poing, dans ce jeu de bagarre en défilement. Sa musique électronique est restée célèbre."],
[1993,"Virtua Fighter","Sega AM2","Arcade, Saturn","Combat","A,G","Premier jeu de combat en 3D en arcade : des personnages en polygones, sans effets spéciaux, centré sur la technique. Jeu de lancement de la Saturn au Japon.","Jeu de lancement"],
[1993,"Cybermorph","Attention to Detail","Atari Jaguar","Tir","O","Un vaisseau libre de ses mouvements affronte des ennemis sur des planètes en 3D. Livré avec la console Atari Jaguar.","Jeu de lancement"],
[1993,"Ridge Racer","Namco","Arcade, PlayStation","Course","A,S","Des courses de voitures avec dérapages contrôlés. Jeu de lancement de la PlayStation au Japon.","Jeu de lancement"],
[1994,"Super Metroid","Nintendo","Super Nintendo","Action-aventure","N","Samus retourne sur la planète Zebes pour récupérer un bébé Metroid. Sa carte et son exploration ont inspiré de nombreux jeux."],
[1995,"Mario's Tennis","Nintendo","Virtual Boy","Sport","N","Du tennis avec les personnages de Mario, en rouge sur fond noir, avec un effet de relief. Livré avec la console, qui fut un échec.","Jeu de lancement"],
[1996,"Mario Kart 64","Nintendo","Nintendo 64","Course","N","Les karts passent à la 3D et on joue à quatre en écran partagé."],
[1996,"Pilotwings 64","Nintendo","Nintendo 64","Simulation","N","On vole en deltaplane, en jetpack ou en gyrocoptère au-dessus d'îles ouvertes. Jeu de lancement de la Nintendo 64.","Jeu de lancement"],
[1996,"Nights into Dreams","Sonic Team","Saturn","Action","G","Un esprit vole librement à travers des rêves, avec un système de score fondé sur les figures aériennes."],
[1996,"Metal Slug","Nazca / SNK","Neo Geo","Action","O","Un jeu de tir en défilement latéral, aux animations dessinées à la main et à l'humour très présent. Un classique de l'arcade."],
[1997,"Snake","Taneli Armanto (Nokia)","Nokia 6110","Action","M","Un serpent grandit en mangeant, sans toucher les murs ni sa queue. Préinstallé sur des millions de téléphones Nokia."],
[1998,"Sonic Adventure","Sonic Team","Dreamcast","Plateforme","G","Sonic passe à la 3D complète, avec six personnages jouables. Jeu de lancement de la Dreamcast.","Jeu de lancement"],
[1999,"Shenmue","Yu Suzuki / Sega AM2","Dreamcast","Aventure","G","Ryo enquête sur le meurtre de son père dans une ville japonaise des années 1980, avec cycle jour-nuit et petits métiers à exercer."],
[2000,"Jet Set Radio","Smilebit","Dreamcast","Action","G","Des jeunes à rollers taguent la ville en échappant à la police, dans un style de dessin animé."],
[2000,"SSX","EA Canada","PlayStation 2","Sport","S","Une course de snowboard acrobatique, avec des figures et des pistes spectaculaires. Jeu de lancement de la PS2.","Jeu de lancement"],
[2000,"Ridge Racer V","Namco","PlayStation 2","Course","S","Les voitures dérapent sur des circuits en 3D plus détaillés. Jeu de lancement de la PS2 au Japon.","Jeu de lancement"],
[2001,"Metal Gear Solid 2: Sons of Liberty","Konami","PlayStation 2","Infiltration","S","Snake puis Raiden s'infiltrent sur un pétrolier puis une plate-forme. Un récit complexe sur l'information et le contrôle."],
[2001,"Super Smash Bros. Melee","HAL Laboratory","GameCube","Combat","N","Les mascottes de Nintendo s'affrontent avec un jeu rapide et technique, qui a donné naissance à une grande scène compétitive."],
[2001,"Luigi's Mansion","Nintendo","GameCube","Aventure","N","Luigi chasse des fantômes dans un manoir avec un aspirateur. Jeu de lancement de la GameCube.","Jeu de lancement"],
[2001,"Project Gotham Racing","Bizarre Creations","Xbox","Course","X","Des courses en ville avec un système de points pour la conduite stylée. Jeu de lancement de la Xbox.","Jeu de lancement"],
[2001,"F-Zero: Maximum Velocity","Nintendo","Game Boy Advance","Course","N","Des courses futuristes à grande vitesse sur console portable. Jeu de lancement de la Game Boy Advance.","Jeu de lancement"],
[2002,"Metroid Fusion","Nintendo R&D1","Game Boy Advance","Action-aventure","N","Samus, infectée par un parasite, explore une station spatiale. L'ambiance est plus angoissante."],
[2004,"Super Mario 64 DS","Nintendo","Nintendo DS","Plateforme","N","Remake du jeu de 1996, avec quatre personnages jouables et des mini-jeux au stylet. Jeu de lancement de la DS.","Jeu de lancement"],
[2004,"Lumines","Q Entertainment","PSP","Réflexion","S","Des blocs de deux couleurs tombent au rythme de la musique. Jeu de lancement de la PSP.","Jeu de lancement"],
[2005,"Nintendogs","Nintendo","Nintendo DS","Simulation","N","On élève un chiot virtuel : on le caresse, on lui parle dans le micro et on le promène avec le stylet."],
[2005,"Programme d'entraînement cérébral du Dr Kawashima","Nintendo","Nintendo DS","Réflexion","N","Des exercices rapides de calcul et de lecture pour « entraîner son cerveau ». Il a élargi le public des consoles portables."],
[2005,"Call of Duty 2","Infinity Ward","Xbox 360, PC","Tir","X,PC","La Seconde Guerre mondiale vue par des soldats britanniques, américains et soviétiques, avec une santé qui se régénère. Jeu de lancement de la Xbox 360.","Jeu de lancement"],
[2005,"Perfect Dark Zero","Rare","Xbox 360","Tir","X","Joanna Dark, agente secrète, mène des missions dans un jeu de lancement de la Xbox 360.","Jeu de lancement"],
[2006,"The Legend of Zelda: Twilight Princess","Nintendo","Wii, GameCube","Aventure","N","Link se transforme en loup dans un Hyrule plus sombre. Jeu de lancement de la Wii.","Jeu de lancement"],
[2006,"Resistance: Fall of Man","Insomniac Games","PlayStation 3","Tir","S","Une invasion extraterrestre dans une Angleterre des années 1950. Jeu de lancement de la PlayStation 3.","Jeu de lancement"],
[2007,"Super Mario Galaxy","Nintendo","Wii","Plateforme","N","Mario saute de planète en planète, avec une gravité qui change selon le terrain."],
[2007,"Uncharted: Drake's Fortune","Naughty Dog","PlayStation 3","Action-aventure","S","Nathan Drake cherche le trésor d'El Dorado, dans une aventure inspirée des films d'Indiana Jones."],
[2009,"Angry Birds","Rovio","Mobile","Réflexion","M","On lance des oiseaux avec une fronde pour détruire les abris de cochons voleurs d'œufs. L'un des plus grands succès sur téléphone."],
[2011,"Pilotwings Resort","Monster Games","Nintendo 3DS","Simulation","N","Vol en avion, en deltaplane et en jetpack au-dessus d'une île. Jeu de lancement de la 3DS, qui mettait le relief en avant.","Jeu de lancement"],
[2012,"Animal Crossing: New Leaf","Nintendo","Nintendo 3DS","Simulation","N","Le joueur devient maire d'un village et décide des bâtiments, des règles et des fêtes."],
[2012,"Fire Emblem Awakening","Intelligent Systems","Nintendo 3DS","Stratégie","N","Stratégie au tour par tour avec mort définitive des personnages et mariages entre soldats."],
[2012,"Uncharted: Golden Abyss","Bend Studio","PS Vita","Action-aventure","S","Drake explore l'Amérique centrale, avec écran tactile et caméra. Jeu de lancement de la PS Vita.","Jeu de lancement"],
[2012,"New Super Mario Bros. U","Nintendo","Wii U","Plateforme","N","Un Mario en 2D haute définition, jouable à cinq. Jeu de lancement de la Wii U.","Jeu de lancement"],
[2013,"Killzone: Shadow Fall","Guerrilla Games","PlayStation 4","Tir","S","Un monde coupé en deux par un mur entre deux peuples ennemis. Jeu de lancement de la PS4.","Jeu de lancement"],
[2013,"Forza Motorsport 5","Turn 10 Studios","Xbox One","Course","X","Une simulation de course automobile. Jeu de lancement de la Xbox One.","Jeu de lancement"],
[2015,"Bloodborne","FromSoftware","PlayStation 4","RPG","S","Dans la ville gothique de Yharnam, on chasse des bêtes. Les combats sont plus rapides que dans Dark Souls."],
[2015,"Splatoon","Nintendo","Wii U","Tir","N","Deux équipes d'enfants-calamars repeignent l'arène avec de l'encre et se déplacent dans leur propre peinture. Nouvelle série de Nintendo."],
[2017,"Super Mario Odyssey","Nintendo EPD","Switch","Plateforme","N","Mario lance son chapeau pour posséder des ennemis et des objets, dans de grands royaumes à explorer."],
[2017,"Mario Kart 8 Deluxe","Nintendo EPD","Switch","Course","N","Version améliorée du jeu de Wii U, avec tous ses contenus et un mode bataille repensé."],
[2017,"Horizon Zero Dawn","Guerrilla Games","PlayStation 4","Action-aventure","S","Aloy chasse des machines géantes en forme d'animaux dans un monde postapocalyptique repris par la nature."],
[2018,"Marvel's Spider-Man","Insomniac Games","PlayStation 4","Action-aventure","S","Peter Parker se balance entre les gratte-ciel de New York. Les déplacements en toile font son charme."],
[2018,"Super Smash Bros. Ultimate","Bandai Namco, Sora","Switch","Combat","N","Tous les combattants de la série réunis, plus de soixante-dix personnages dès sa sortie."],
[2018,"Beat Saber","Beat Games","PC, Quest, PS VR","Rythme","PC","En réalité virtuelle, on tranche des cubes au rythme de la musique avec deux sabres lumineux."],
[2020,"Astro's Playroom","Team Asobi","PlayStation 5","Plateforme","S","Fourni avec la PS5 : un petit robot visite des mondes inspirés des composants de la console et présente la manette DualSense.","Jeu de lancement"],
[2021,"Returnal","Housemarque","PlayStation 5","Tir","S","Selene s'écrase sur une planète et revit sans cesse la même journée. Un jeu de tir d'arcade à structure de roguelike."],
[2021,"Halo Infinite","343 Industries","PC, Xbox One, Xbox Series","Tir","PC,X","Le Master Chief revient dans un monde ouvert sur l'anneau Zeta Halo. Prévu pour le lancement de la Xbox Series, il a été reporté à décembre 2021."],
[2021,"Forza Horizon 5","Playground Games","PC, Xbox One, Xbox Series","Course","PC,X","Une course en monde ouvert au Mexique, sur une grande carte variée."],
[2025,"Mario Kart World","Nintendo EPD","Switch 2","Course","N","Les courses se déroulent dans un monde ouvert relié, jusqu'à vingt-quatre pilotes. Jeu de lancement de la Switch 2.","Jeu de lancement"],
[2025,"Donkey Kong Bananza","Nintendo EPD","Switch 2","Plateforme","N","Donkey Kong creuse et détruit le décor pour trouver des bananes d'or."],
[2026,"Hytale","Hypixel Studios","PC","Bac à sable","PC","Jeu d'aventure et de construction en cubes, avec des outils de création intégrés. Sorti en accès anticipé en janvier."],
[2026,"Nioh 3","Team Ninja","PC, PS5","Action","PC,S","Troisième épisode de ce jeu d'action au Japon féodal, aux combats au sabre exigeants, avec un style samouraï et un style ninja."],
[2026,"Dragon Quest VII Reimagined","Square Enix","PC, Switch, Switch 2, PS5, Xbox Series","RPG","PC,N,S,X","Remake du jeu de rôle de 2000, où un groupe de jeunes restaure des îles disparues en voyageant dans le passé. Décors en forme de diorama."],
[2026,"Mewgenics","Edmund McMillen, Tyler Glaiel","PC","Stratégie","PC","Un jeu de tactique au tour par tour où l'on élève des chats avant de les envoyer au combat. Humour noir, par l'auteur de The Binding of Isaac."],
[2026,"Resident Evil Requiem","Capcom","PC, Switch 2, PS5, Xbox Series","Horreur","PC,N,S,X","Neuvième épisode numéroté de la série. Grace Ashcroft, analyste du FBI, enquête sur des morts mystérieuses et Leon Kennedy revient."],
[2026,"Pokémon Pokopia","Game Freak, Omega Force","Switch 2","Simulation","N","Sous les traits d'un Ditto déguisé en humain, on rebâtit un monde désert avec l'aide de Pokémon : construction, culture et vie en commun."],
[2026,"Marathon","Bungie","PC, PS5, Xbox Series","Tir","PC,S,X","Un jeu de tir d'extraction : on part en mission, on rapporte du butin et on tente de s'échapper vivant. Il reprend le nom d'une série de Bungie des années 1990."],
[2026,"Slay the Spire II","Mega Crit","PC","Réflexion","PC","Suite du jeu de cartes roguelike où l'on gravit une tour en construisant son paquet. Sorti en accès anticipé en mars."],
[2026,"Crimson Desert","Pearl Abyss","PC, Mac, PS5, Xbox Series","Action-aventure","PC,S,X","Le mercenaire Kliff explore le continent de Pywel dans un monde ouvert aux combats exigeants. Du studio coréen de Black Desert."],
[2026,"Pragmata","Capcom","PC, Switch 2, PS5, Xbox Series","Action-aventure","PC,N,S,X","Un astronaute et une androïde, Diana, voyagent sur la Lune : il tire, elle pirate les ennemis en même temps."],
[2026,"Saros","Housemarque","PS5","Action","S","Les créateurs de Returnal reviennent avec un jeu de tir d'arcade à structure de roguelite, sur la planète Carcosa."],
[2026,"Subnautica 2","Unknown Worlds Entertainment","PC, Xbox Series","Survie","PC,X","Suite du jeu de survie sous-marine sur une planète océan. Sorti en accès anticipé en mai."],
[2026,"Forza Horizon 6","Playground Games","PC, Xbox Series","Course","PC,X","La série de courses en monde ouvert part pour le Japon, avec voitures, festival et routes de campagne comme de ville."],
[2026,"Mina the Hollower","Yacht Club Games","PC, Switch, Switch 2, PS4, PS5, Xbox One, Xbox Series","Action-aventure","PC,N,S,X","Une chasseuse armée d'un fouet explore un monde sombre en pixel art. Du studio de Shovel Knight."],
[2026,"Palworld","Pocketpair","PC, PS5, Xbox One, Xbox Series","Aventure","PC,S,X","On capture des créatures pour les faire combattre, construire et travailler. Version 1.0 sortie en juillet, après l'accès anticipé de 2024."],
[2026,"Halo: Campaign Evolved","Halo Studios","PC, PS5, Xbox Series","Tir","PC,S,X","Remake de la campagne de Halo: Combat Evolved avec un moteur plus récent, et une première sortie sur PlayStation."],
[2026,"Grand Theft Auto VI","Rockstar Games","PS5, Xbox Series","Action","S,X","Retour à Vice City et dans l'État fictif de Leonida, avec un duo de criminels, Lucia et Jason. Sorti le 19 novembre 2026 après plusieurs reports."]
];

const FAM = {A:"Arcade", PC:"Ordinateur", N:"Nintendo", S:"PlayStation", G:"Sega", X:"Xbox", M:"Mobile", O:"Autres machines"};
// Machines, par ordre de sortie : le nom sert de filtre, l'expression repère la machine dans le champ plateformes.
const CONS = [
["Magnavox Odyssey",/Odyssey/],["Atari 2600",/Atari 2600/],["Intellivision",/Intellivision/],["Vectrex",/Vectrex/],
["NES / Famicom",/\bNES\b/],["Master System",/Master System/],["PC Engine",/PC Engine/],["Mega Drive",/Mega Drive/],
["Game Boy",/Game Boy(?! Advance)/],["Super Nintendo",/Super Nintendo/],["Neo Geo",/Neo Geo/],["Game Gear",/Game Gear/],
["Atari Jaguar",/Jaguar/],["Saturn",/Saturn/],["PlayStation",/PlayStation(?! ?[2-9])/],["Virtual Boy",/Virtual Boy/],
["Nintendo 64",/Nintendo 64/],["Dreamcast",/Dreamcast/],["PlayStation 2",/PlayStation 2|PS2/],["GameCube",/GameCube/],
["Xbox",/\bXbox\b(?! (360|One|Series))/],["Game Boy Advance",/Game Boy Advance/],["Nintendo DS",/Nintendo DS/],["PSP",/PSP/],
["Xbox 360",/Xbox 360/],["PlayStation 3",/PlayStation 3|PS3/],["Wii",/\bWii\b(?! U)/],["Nintendo 3DS",/3DS/],
["PS Vita",/Vita/],["Wii U",/Wii U/],["PlayStation 4",/PlayStation 4|PS4/],["Xbox One",/Xbox One/],["Switch",/\bSwitch\b(?! 2)/],
["PlayStation 5",/PlayStation 5|PS5/],["Xbox Series",/Xbox Series/],["Switch 2",/Switch 2/]
];
const ERAS = [["Avant 1980",0,1979],["1980",1980,1989],["1990",1990,1999],["2000",2000,2009],["2010",2010,2019],["2020",2020,2099]];
const eraLabel = y => y < 1980 ? "Avant 1980" : Math.floor(y/10)*10 + "";
const $ = id => document.getElementById(id);
const state = { q:"", genre:"", plat:"", sort:"asc", era:null };

const norm = s => s.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g,"");
const games = D.map(r => ({year:r[0], title:r[1], dev:r[2], plats:r[3], genre:r[4], fam:r[5].split(","), sum:r[6], extra:r[7]||"", cons:CONS.filter(c => c[1].test(r[3])).map(c => c[0]), hay:norm(r[1]+" "+r[2]+" "+r[3]+" "+r[4]+" "+r[6])}));

function init(){
  const genres = [...new Set(games.map(g => g.genre))].sort((a,b)=>a.localeCompare(b,"fr"));
  $("genre").innerHTML = '<option value="">Tous les genres</option>' + genres.map(g => `<option>${g}</option>`).join("");
  $("plat").innerHTML = '<option value="">Toutes les plateformes</option><optgroup label="Par marque">' + Object.entries(FAM).map(([k,v]) => `<option value="f:${k}">${v}</option>`).join("") + '</optgroup><optgroup label="Par console">' + CONS.filter(c => games.some(g => g.cons.includes(c[0]))).map(c => `<option value="c:${c[0]}">${c[0]}</option>`).join("") + '</optgroup>';
  $("eras").innerHTML = ERAS.map((e,i) => `<button type="button" class="chip" data-i="${i}" aria-pressed="false">${e[0]}${i>0&&i<6?"s":""}</button>`).join("");
  $("q").addEventListener("input", e => { state.q = norm(e.target.value.trim()); render(); });
  $("genre").addEventListener("change", e => { state.genre = e.target.value; render(); });
  $("plat").addEventListener("change", e => { state.plat = e.target.value; render(); });
  $("sort").addEventListener("change", e => { state.sort = e.target.value; render(); });
  $("eras").addEventListener("click", e => {
    const b = e.target.closest("button"); if(!b) return;
    const i = +b.dataset.i; state.era = state.era === i ? null : i; render();
  });
  $("reset").addEventListener("click", () => {
    state.q=""; state.genre=""; state.plat=""; state.sort="asc"; state.era=null;
    $("q").value=""; $("genre").value=""; $("plat").value=""; $("sort").value="asc"; render();
  });
  render();
}

function render(){
  document.querySelectorAll("#eras .chip").forEach(b => b.setAttribute("aria-pressed", String(+b.dataset.i === state.era)));
  let list = games.filter(g =>
    (!state.q || g.hay.includes(state.q)) &&
    (!state.genre || g.genre === state.genre) &&
    (!state.plat || (state.plat.startsWith("f:") ? g.fam.includes(state.plat.slice(2)) : g.cons.includes(state.plat.slice(2)))) &&
    (state.era === null || (g.year >= ERAS[state.era][1] && g.year <= ERAS[state.era][2])));
  if(state.sort === "asc") list.sort((a,b)=>a.year-b.year || a.title.localeCompare(b.title,"fr"));
  else if(state.sort === "desc") list.sort((a,b)=>b.year-a.year || a.title.localeCompare(b.title,"fr"));
  else list.sort((a,b)=>a.title.localeCompare(b.title,"fr"));
  $("count").textContent = list.length + " jeu" + (list.length>1?"x":"") + " sur " + games.length;
  if(!list.length){ $("list").innerHTML = '<p class="empty">Aucun jeu ne correspond. Essayez un autre mot ou retirez un filtre.</p>'; return; }
  const card = g => `<article class="game"><div class="meta"><span class="year">${g.year}</span><span>${esc(g.plats)}</span></div><h3>${esc(g.title)}</h3><div class="dev">${esc(g.dev)}</div><p class="sum">${esc(g.sum)}</p><div class="tags"><span class="tag">${esc(g.genre)}</span>${g.extra ? `<span class="tag tag2">${esc(g.extra)}</span>` : ""}</div></article>`;
  if(state.sort === "az"){
    $("list").innerHTML = `<section class="era"><div class="grid">${list.map(card).join("")}</div></section>`; return;
  }
  const groups = []; 
  list.forEach(g => { const k = eraLabel(g.year); let last = groups[groups.length-1]; if(!last || last.k !== k){ last = {k, items:[]}; groups.push(last); } last.items.push(g); });
  $("list").innerHTML = groups.map(gr => `<section class="era"><div class="era-head"><h2>${gr.k === "Avant 1980" ? gr.k : gr.k + "s"}</h2><span>${gr.items.length} jeu${gr.items.length>1?"x":""}</span></div><div class="grid">${gr.items.map(card).join("")}</div></section>`).join("");
}
function esc(s){ return String(s).replace(/[&<>"]/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c])); }
init();
</script>

</body></html>
