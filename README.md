<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frise Chronologique : 100 Dates Clés de l'Informatique & NSI</title>
    <style>
        :root {
            --primary: #2563eb;
            --secondary: #3b82f6;
            --bg: #f8fafc;
            --text: #1e293b;
            --card-bg: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
        }

        header h1 {
            color: var(--primary);
            margin-bottom: 10px;
        }

        .search-container {
            max-width: 500px;
            margin: 20px auto;
            position: relative;
        }

        .search-container input {
            width: 100%;
            padding: 12px 20px;
            border: 2px solid #cbd5e1;
            border-radius: 25px;
            font-size: 16px;
            outline: none;
            transition: border-color 0.3s;
        }

        .search-container input:focus {
            border-color: var(--primary);
        }

        /* La Frise Chronologique */
        .timeline {
            position: relative;
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px 0;
        }

        /* Ligne centrale */
        .timeline::after {
            content: '';
            position: absolute;
            width: 6px;
            background-color: var(--primary);
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -3px;
            border-radius: 3px;
        }

        /* Conteneur des cartes */
        .container {
            padding: 10px 40px;
            position: relative;
            background-color: inherit;
            width: 50%;
        }

        /* Les ronds sur la ligne centrale */
        .container::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            right: -10px;
            background-color: white;
            border: 4px solid var(--secondary);
            top: 25px;
            border-radius: 50%;
            z-index: 1;
            transition: background-color 0.3s;
        }

        .left { left: 0; }
        .right { left: 50%; }

        .right::after { left: -10px; }

        /* Le contenu des cartes */
        .content {
            padding: 20px;
            background-color: var(--card-bg);
            position: relative;
            border-radius: 8px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            transition: transform 0.2s;
        }

        .content:hover {
            transform: scale(1.02);
        }

        .date {
            font-weight: bold;
            font-size: 1.2rem;
            color: var(--primary);
            margin-bottom: 5px;
        }

        .title {
            font-weight: 700;
            margin-bottom: 8px;
            font-size: 1.1rem;
        }

        .desc {
            font-size: 0.95rem;
            line-height: 1.4;
            color: #475569;
        }

        /* Responsive */
        @media screen and (max-width: 768px) {
            .timeline::after { left: 31px; }
            .container {
                width: 100%;
                padding-left: 70px;
                padding-right: 25px;
            }
            .container::after {
                left: 21px;
                right: auto;
            }
            .right { left: 0%; }
        }
    </style>
</head>
<body>

    <header>
        <h1>Frise Chronologique de l'Informatique & NSI</h1>
        <p>Découvrez 100 dates majeures qui ont façonné le monde numérique.</p>
        <div class="search-container">
            <input type="text" id="searchInput" placeholder="Rechercher un événement, un mot-clé, une date...">
        </div>
    </header>

    <div class="timeline" id="timeline">
        </div>

    <script>
        // Base de données des 100 dates clés (NSI / Informatique)
        const timelineData = [
            { year: "v. -2700", title: "Le boulier", desc: "Invention de l'abaque (boulier), l'un des premiers outils d'aide au calcul mécanique." },
            { year: "v. -300", title: "Éléments d'Euclide", desc: "Présentation de l'algorithme d'Euclide pour calculer le PGCD de deux nombres, premier algorithme officiel." },
            { year: "v. 820", title: "Al-Khwarizmi", desc: "Le mathématicien persan écrit un traité introduisant le système décimal et donne son nom au mot 'algorithme'." },
            { year: "1614", title: "Logarithmes de John Napier", desc: "Invention des logarithmes, simplifiant grandement les calculs astronomiques et mathématiques." },
            { year: "1623", title: "Horloge à calcul de Schickard", desc: "Premier projet de machine à calculer mécanique capable d'additionner et soustraire." },
            { year: "1642", title: "La Pascaline de Blaise Pascal", desc: "Première machine à calculer mécanique fonctionnelle et commercialisée." },
            { year: "1673", title: "Calculateur de Leibniz", desc: "Gottfried Wilhelm Leibniz conçoit une machine capable de faire des multiplications et divisions." },
            { year: "1679", title: "Système binaire moderne", desc: "Leibniz formalise le système de numération binaire (0 et 1), base de l'informatique." },
            { year: "1801", title: "Métier à tisser de Jacquard", desc: "Utilisation de cartes perforées pour automatiser les motifs de tissage : ancêtre de la programmation." },
            { year: "1822", title: "Machine de différence de Babbage", desc: "Charles Babbage conçoit une machine mécanique pour calculer des tables mathématiques." },
            { year: "1837", title: "Machine analytique de Babbage", desc: "Concept du premier ordinateur mécanique programmable (mémoire, processeur, entrées/sorties)." },
            { year: "1843", title: "Premier algorithme d'Ada Lovelace", desc: "Ada Lovelace écrit le premier véritable algorithme destiné à être exécuté par une machine : première programmeuse au monde." },
            { year: "1854", title: "Algèbre de Boole", desc: "George Boole publie ses travaux sur la logique symbolique, fondant l'algèbre booléenne (ET, OU, NON)." },
            { year: "1890", title: "Machine tabulatrice de Hollerith", desc: "Utilisée pour le recensement américain, elle utilise des cartes perforées. Hollerith fondera plus tard l'ancêtre d'IBM." },
            { year: "1936", title: "Machine de Turing", desc: "Alan Turing publie son article fondateur définissant un modèle mathématique universel de calculabilité." },
            { year: "1936", title: "Thèse de Church-Turing", desc: "Établissement de l'équivalence entre la calculabilité informatique et les fonctions récursives." },
            { year: "1937", title: "Architecture des circuits logiques", desc: "Claude Shannon montre comment appliquer l'algèbre de Boole aux circuits de relais électriques." },
            { year: "1938", title: "Le Z1 de Konrad Zuse", desc: "Premier ordinateur mécanique programmable binaire." },
            { year: "1943", title: "Le Colossus", desc: "Premier calculateur électronique programmable britannique, conçu pour décrypter les codes secrets allemands Lorenz." },
            { year: "1944", title: "L'architecture de von Neumann", desc: "John von Neumann décrit la structure moderne des ordinateurs (données et programmes partagent la même mémoire)." },
            { year: "1945", title: "L'ENIAC", desc: "Premier ordinateur entièrement électronique, généraliste et Turing-complet aux États-Unis." },
            { year: "1947", title: "Invention du Transistor", desc: "Inventé par Shockley, Bardeen et Brattain aux laboratoires Bell. Remplace les tubes à vide, ouvrant la voie à la miniaturisation." },
            { year: "1947", title: "Premier 'Bug'", desc: "Grace Hopper découvre un vrai papillon de nuit (bug) bloquant un relais du Harvard Mark II : popularisation du terme." },
            { year: "1948", title: "Théorie de l'information de Shannon", desc: "Définition mathématique du 'bit' comme unité de mesure de l'information." },
            { year: "1949", title: "Création de l'EDSAC", desc: "Premier ordinateur opérationnel à stocker ses programmes en mémoire selon l'architecture de von Neumann." },
            { year: "1951", title: "Premier compilateur", desc: "Grace Hopper conçoit le compilateur A-0, permettant de traduire un code source en langage machine." },
            { year: "1953", title: "IBM 701", desc: "Premier ordinateur commercialisé à grande échelle par IBM." },
            { year: "1956", title: "Naissance de l'Intelligence Artificielle", desc: "Conférence de Dartmouth où le terme 'Intelligence Artificielle' est inventé par John McCarthy." },
            { year: "1957", title: "Création du langage FORTRAN", desc: "Développé par John Backus pour IBM, c'est le premier langage de programmation de haut niveau largement adopté." },
            { year: "1958", title: "Invention du Circuit Intégré", desc: "Jack Kilby (Texas Instruments) et Robert Noyce (Fairchild) intègrent plusieurs transistors sur une puce de silicium." },
            { year: "1958", title: "Création du langage LISP", desc: "Créé par John McCarthy, il introduit la programmation fonctionnelle et devient le langage phare de l'IA." },
            { year: "1959", title: "Création du langage COBOL", desc: "Conçu pour les applications de gestion commerciale, grandement influencé par les travaux de Grace Hopper." },
            { year: "1961", title: "Premiers systèmes à temps partagé (Time-Sharing)", desc: "Le CTSS du MIT permet à plusieurs utilisateurs de partager les ressources d'un ordinateur simultanément." },
            { year: "1962", title: "Le mot 'Informatique'", desc: "Création du néologisme par l'ingénieur français Philippe Dreyfus (contraction d'Information et Automatique)." },
            { year: "1963", title: "Le code ASCII", desc: "Normalisation du codage des caractères sur 7 bits pour l'échange d'informations." },
            { year: "1963", title: "Invention de la Souris", desc: "Douglas Engelbart conçoit le premier prototype de souris informatique en bois." },
            { year: "1964", title: "Présentation du Basic", desc: "Langage de programmation simple créé pour démocratiser l'accès au code." },
            { year: "1965", title: "La Loi de Moore", desc: "Gordon Moore postule que le nombre de transistors sur une puce double environ tous les deux ans." },
            { year: "1968", title: "La 'Mère de toutes les démos'", desc: "Douglas Engelbart présente la souris, le traitement de texte, le glisser-déposer et la visioconférence." },
            { year: "1969", title: "Création d'ARPANET", desc: "Mise en réseau des premiers ordinateurs universitaires américains, l'ancêtre d'Internet." },
            { year: "1969", title: "Création du système UNIX", desc: "Ken Thompson et Dennis Ritchie développent le système d'exploitation Unix aux Laboratoires Bell." },
            { year: "1970", title: "Modèle Relationnel des Bases de Données", desc: "Edgar F. Codd publie les principes des bases de données relationnelles et de l'algèbre relationnelle." },
            { year: "1970", title: "Langage Pascal", desc: "Créé par Niklaus Wirth, conçu pour enseigner la programmation structurée de manière rigoureuse." },
            { year: "1971", title: "Premier microprocesseur : Intel 4004", desc: "Toute l'unité centrale de calcul est rassemblée sur une seule et unique puce de silicium." },
            { year: "1971", title: "Envoi du premier Email", desc: "Ray Tomlinson envoie le premier message réseau et choisit l'arobase (@) comme séparateur." },
            { year: "1972", title: "Création du langage C", desc: "Dennis Ritchie développe le C, langage universel, performant et à la base de la réécriture d'UNIX." },
            { year: "1972", title: "Création de Pong", desc: "Atari lance Pong, marquant le début de l'industrie grand public des jeux vidéo." },
            { year: "1973", title: "Le protocole TCP", desc: "Vinton Cerf et Robert Kahn conçoivent le protocole de communication qui structurera Internet." },
            { year: "1973", title: "Le Xerox Alto", desc: "Premier ordinateur doté d'une interface graphique moderne (fenêtres, icônes) et d'une souris." },
            { year: "1974", title: "Création du langage SQL", desc: "Développé chez IBM par Chamberlin et Boyce pour interroger les bases de données relationnelles." },
            { year: "1975", title: "Fondation de Microsoft", desc: "Bill Gates et Paul Allen s'associent pour vendre un interpréteur BASIC pour l'Altair 8800." },
            { year: "1976", title: "Fondation d'Apple", desc: "Steve Jobs et Steve Wozniak créent Apple et lancent l'Apple I." },
            { year: "1977", title: "Algorithme RSA", desc: "Rivest, Shamir et Adleman inventent le premier système de cryptographie asymétrique à clé publique." },
            { year: "1977", title: "Sortie de l'Apple II", desc: "L'un des premiers ordinateurs personnels de masse à connaître un immense succès commercial." },
            { year: "1979", title: "Création du tableur VisiCalc", desc: "Premier logiciel de feuille de calcul, transformant le micro-ordinateur en un outil professionnel." },
            { year: "1981", title: "Lancement de l'IBM PC (et MS-DOS)", desc: "IBM s'impose sur le marché pro ; Microsoft fournit le système d'exploitation MS-DOS." },
            { year: "1982", title: "Lancement du Minitel en France", desc: "Succès télématique français préfigurant les services en ligne grand public." },
            { year: "1983", title: "Création du DNS", desc: "Paul Mockapetris conçoit le Domain Name System pour traduire les adresses IP en noms de domaine." },
            { year: "1983", title: "Le Projet GNU", desc: "Richard Stallman lance le projet GNU pour créer un système d'exploitation entièrement libre." },
            { year: "1983", title: "Langage C++", desc: "Bjarne Stroustrup ajoute les concepts de programmation orientée objet (POO) au langage C." },
            { year: "1984", title: "Lancement du Macintosh d'Apple", desc: "Premier ordinateur grand public avec souris et interface graphique à grand succès, popularisé par un spot mythique." },
            { year: "1985", title: "Sortie de Windows 1.0", desc: "Première tentative de Microsoft d'ajouter une interface graphique au-dessus de MS-DOS." },
            { year: "1985", title: "Création de la Free Software Foundation (FSF)", desc: "Création par Stallman pour défendre le logiciel libre et rédaction de la licence GPL." },
            { year: "1989", title: "Invention du World Wide Web", desc: "Tim Berners-Lee conçoit le Web au CERN (protocoles HTTP, langage HTML, URL)." },
            { year: "1991", title: "Naissance du Noyau Linux", desc: "L'étudiant finlandais Linus Torvalds publie le code source de son noyau, complétant le projet GNU." },
            { year: "1991", title: "Création de Python", desc: "Guido van Rossum publie la première version de Python, axé sur la lisibilité du code." },
            { year: "1991", title: "Norme Unicode", desc: "Première version d'Unicode visant à coder de manière uniforme tous les textes de la planète." },
            { year: "1993", title: "Navigateur NCSA Mosaic", desc: "Premier navigateur Web graphique populaire à afficher les images au milieu du texte." },
            { year: "1995", title: "Arrivée de Java", desc: "Développé par Sun Microsystems, avec sa promesse : 'Écrire une fois, exécuter partout' grâce à la JVM." },
            { year: "1995", title: "Création de JavaScript", desc: "Créé en 10 jours par Brendan Eich pour le navigateur Netscape afin de rendre les pages dynamiques." },
            { year: "1995", title: "Lancement de PHP et MySQL", desc: "Outils fondamentaux pour le développement de sites Web dynamiques connectés à des bases de données." },
            { year: "1995", title: "Sortie de Windows 95", desc: "Succès planétaire introduisant le menu Démarrer et l'architecture 32 bits grand public." },
            { year: "1996", title: "Feuille de style CSS 1.0", desc: "Séparation officielle du contenu (HTML) et de la mise en forme graphique sur le Web." },
            { year: "1996", title: "Deep Blue bat Kasparov", desc: "Le supercalculateur d'IBM bat le champion du monde d'échecs en titre, marquant l'histoire de l'IA." },
            { year: "1998", title: "Fondation de Google", desc: "Larry Page et Sergey Brin lancent leur moteur de recherche basé sur l'algorithme PageRank." },
            { year: "1999", title: "Wi-Fi (Norme 802.11b)", desc: "Démocratisation des réseaux locaux sans fil à haut débit pour le grand public." },
            { year: "2000", title: "Le bug de l'an 2000", desc: "Passage à l'an 2000 redouté à cause du codage des années sur 2 chiffres. Corrigé à temps mondiale." },
            { year: "2001", title: "Lancement de Wikipédia", desc: "Création de l'encyclopédie collaborative en ligne, symbole du Web 2.0." },
            { year: "2001", title: "Sortie de Mac OS X", desc: "Apple refonde son système sur des bases Unix solides (BSD)." },
            { year: "2004", title: "Lancement de Facebook", desc: "Mark Zuckerberg crée TheFacebook, propulsant l'ère des réseaux sociaux de masse." },
            { year: "2005", title: "Création de Git", desc: "Linus Torvalds crée Git, le système de gestion de versions décentralisé devenu incontournable." },
            { year: "2006", title: "Lancement d'Amazon Web Services (AWS)", desc: "Naissance officielle du Cloud Computing moderne permettant de louer de la puissance de calcul." },
            { year: "2007", title: "Sortie de l'iPhone", desc: "Apple révolutionne l'informatique mobile. Le smartphone devient le terminal d'accès principal à Internet." },
            { year: "2008", title: "Lancement d'Android", desc: "Google lance son système d'exploitation mobile open-source basé sur Linux." },
            { year: "2008", title: "Le Bitcoin et la Blockchain", desc: "Satoshi Nakamoto publie le livre blanc du Bitcoin, introduisant les registres distribués." },
            { year: "2009", title: "Apparition de Node.js", desc: "Permet d'exécuter JavaScript côté serveur, unifiant le développement Web." },
            { year: "2010", title: "Le protocole IPv6", desc: "Accélération du déploiement pour pallier la pénurie d'adresses du protocole IPv4." },
            { year: "2012", title: "Révolution du Deep Learning (AlexNet)", desc: "Une avancée majeure en vision par ordinateur relance massivement l'engouement pour l'IA et les réseaux de neurones." },
            { year: "2012", title: "Lancement du Raspberry Pi", desc: "Nano-ordinateur monocarte à très bas prix conçu pour encourager l'apprentissage de l'informatique." },
            { year: "2013", title: "Lancement de Docker", desc: "Popularisation de la conteneurisation d'applications, transformant le déploiement logiciel." },
            { year: "2014", title: "Réseaux antagonistes génératifs (GAN)", desc: "Ian Goodfellow invente les GAN, permettant le développement futur des IA génératives d'images." },
            { year: "2014", title: "Spécification HTML5", desc: "Le W3C finalise la norme HTML5 intégrant nativement le multimédia sans plugins (comme Flash)." },
            { year: "2015", title: "Création de Kubernetes", desc: "Google livre en open source cet outil d'orchestration de conteneurs à grande échelle." },
            { year: "2016", title: "AlphaGo bat Lee Sedol", desc: "L'IA de Google DeepMind bat le champion du monde de jeu de Go, défi jugé impossible à résoudre si tôt." },
            { year: "2017", title: "L'architecture Transformer", desc: "Google publie 'Attention Is All You Need', posant les bases fondamentales des modèles d'IA modernes (LLM)." },
            { year: "2018", title: "Application du RGPD", desc: "Entrée en vigueur du Règlement Général sur la Protection des Données en Europe (majeur en NSI)." },
            { year: "2019", title: "Création de la spécialité NSI", desc: "Introduction officielle de la spécialité 'Numérique et Sciences Informatiques' au baccalauréat en France." },
            { year: "2019", title: "Suprématie quantique d'un processeur", desc: "Google annonce avoir atteint la suprématie quantique avec son processeur Sycamore." },
            { year: "2021", title: "Lancement du télescope James Webb", desc: "L'informatique embarquée et le traitement de données massives permettent d'imager le début de l'univers." },
            { year: "2022", title: "Déploiement massif des IA génératives (ChatGPT)", desc: "L'accès public aux grands modèles de langage (LLM) bouleverse le développement logiciel et la société." }
        ];

        const timelineContainer = document.getElementById('timeline');
        const searchInput = document.getElementById('searchInput');

        // Fonction pour afficher la frise
        function renderTimeline(data) {
            timelineContainer.innerHTML = '';
            data.forEach((item, index) => {
                const containerDiv = document.createElement('div');
                containerDiv.classList.add('container');
                // Alterne gauche et droite pour le design
                containerDiv.classList.add(index % 2 === 0 ? 'left' : 'right');

                containerDiv.innerHTML = `
                    <div class="content">
                        <div class="date">${item.year}</div>
                        <div class="title">${item.title}</div>
                        <div class="desc">${item.desc}</div>
                    </div>
                `;
                timelineContainer.appendChild(containerDiv);
            });
        }

        // Événement pour la barre de recherche
        searchInput.addEventListener('input', (e) => {
            const searchTerm = e.target.value.toLowerCase();
            const filteredData = timelineData.filter(item => 
                item.year.toLowerCase().includes(searchTerm) ||
                item.title.toLowerCase().includes(searchTerm) ||
                item.desc.toLowerCase().includes(searchTerm)
            );
            renderTimeline(filteredData);
        });

        // Premier affichage au chargement
        renderTimeline(timelineData);
    </script>

</body>
</html>
