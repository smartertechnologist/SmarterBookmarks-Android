# Journal des modifications

### Version 1.7.1 – 1er janvier 2027

#### Signets et collections

- Triez les signets par **ordre des collections**, y compris les collections imbriquées. Choisissez **Largeur d’abord** ou **Profondeur d’abord**.
- Déplacez ensemble plusieurs signets ou collections sélectionnés en tri personnalisé. L’aperçu montre les éléments sélectionnés en déplacement.
- Dans l’onglet **Signets**, accédez directement à **Trier par** et **Grouper par** depuis le menu. Le tri apparaît près de la recherche si la place le permet.

#### Menus

- Les sous-menus s’ouvrent sur place. Touchez leur en-tête pour revenir au menu précédent.

#### Corrections

- Correction de l’ordre des collections imbriquées et intelligentes.
- Amélioration du sélecteur d’images des signets.
- Correction du texte grec lors de l’importation de signets HTML.

### Version 1.7.0 – 30 décembre 2026

#### Profils

- Créez des profils indépendants (par exemple Personnel, Travail, Études), chacun avec ses signets, collections, étiquettes, notes, sessions de navigation, synchronisation et sauvegardes. La version gratuite comprend Personnel. Pro permet de créer un nombre illimité de profils.
- Choisissez le profil de destination lors de la création ou du partage d’un signet, sans changer le profil actif dans l’application.

#### Tableau de bord

- Ajoutez un aperçu web au tableau de bord et touchez-le pour ouvrir la page.

#### Navigateur

- Correction de l’indicateur de téléchargement bloqué et des barres du navigateur qui masquaient le bas de certaines pages.
- Les liens compatibles « Ouvrir dans l’application » peuvent lancer une application installée.
- Si le lien de téléchargement a expiré ou si l’accès est refusé, le navigateur vous invite à rouvrir la page pour obtenir un nouveau lien.

#### Synchronisation

- La synchronisation conserve les dates de création des signets existants. Désactiver la synchronisation cloud arrête ses tâches en arrière-plan.

#### Apparence

- La barre du bas rétrécit en descendant et grandit en remontant. Les boutons et les écrans de sélection ont un nouveau look.
- La barre d’état correspond désormais à la barre d’outils principale en modes clair et sombre.
- Les listes de signets, collections, notes et étiquettes utilisent une typographie plus cohérente. Les titres des signets restent en caractères normaux par défaut, avec l’option Titres en gras toujours disponible.
- Un contour discret permet de mieux distinguer les notes.
- Choisissez Auto, Compacte ou Développée dans Apparence → Navigation pour régler la taille de la barre du bas.

### Version 1.6.11 – 2 décembre 2026

#### Sauvegardes

- Avec Pro, enregistrez les sauvegardes planifiées ou lancées à la demande sur l’appareil, dans Google Drive et dans Dropbox.
- La liste des sauvegardes réunit les copies des trois emplacements, avec une icône et un filtre pour chacun.
- Choisissez le nombre de sauvegardes à conserver et les emplacements auxquels la limite s’applique. Les anciennes copies Drive sont placées dans la corbeille.
- La date et l’heure de la prochaine sauvegarde sont conservées lorsque vous rouvrez l’application.

#### Signets et navigateur

- Utilisez **Citer la page** dans le navigateur pour prévisualiser et copier une citation dans le texte ou une référence Web complète de style APA. Le nom de l’auteur et la date sont remplis lorsque la page les fournit. Depuis un signet, vous pouvez aussi enregistrer la référence dans une note.
- **Enregistrer les détails de la citation** conserve le titre, l’auteur, la date et le site sur un signet enregistré. Avec **Glisser les liens et citations**, maintenez la poignée d’une citation pour faire glisser la référence complète vers une autre application.
- Dans **Collections → Outils**, **Review duplicate collections** fusionne les collections ordinaires du dossier ouvert qui portent le même nom, y compris celles dont le nom ne diffère que par un numéro. Vous choisissez la copie à conserver. Ses signets et ses sous-dossiers correspondants restent avec cette copie.
- **Conserver l’URL d’origine pour ces sites**, sous **Paramètres → Signets → Comportement**, garde l’adresse enregistrée pour ces domaines tant que **Enregistrer les URL résolues** est activé.
- **Paramètres → À propos** affiche aussi **Smarter Budget** et **Smarter Agent**.
- Partagez ou copiez la page ouverte directement depuis le menu du navigateur. L’accueil du navigateur affiche d’abord les signets épinglés, puis les plus consultés.
- Fermez toutes les bulles ouvertes depuis le menu des bulles.

#### Corrections

- Les passages surlignés restent distincts lorsque la page change. Vous pouvez annuler la suppression d’un ou de plusieurs surlignages.
- Correction d’un plantage qui pouvait survenir en fermant l’écran Pro pendant le chargement des offres.
- Correction de blocages à l’ouverture ou à la modification de notes Markdown. La touche Entrée après une ligne en gras crée désormais une ligne vide.

### Version 1.6.10 – 19 novembre 2026

#### Synchronisation cloud

- Amélioration de la synchronisation des signets, des signets épinglés et des collections.
- La synchronisation utilise moins de mémoire et évite certains envois inutiles.
- Amélioration des commandes, de l’affichage de la progression, des nouvelles tentatives automatiques et des vérifications de connexion à Dropbox.

#### Smartie

- Amélioration de la recherche de signets et des messages d’erreur Gemini.

#### Signets

- Amélioration de l’enregistrement et de l’actualisation des signets.
- Réduction de la consommation de mémoire lors du calcul de l’espace des aperçus hors ligne sur Android 8 et versions ultérieures.

### Version 1.6.9 – 9 novembre 2026

#### Nouveautés

- Utilisez OpenRouter avec Smartie et les tâches IA. Ajoutez votre clé API OpenRouter dans **Fonctionnalités de l’IA → Configuration IA → Fournisseurs → OpenRouter**, puis sélectionnez OpenRouter pour Smartie. Les tâches IA utilisent le modèle choisi pour Smartie.
- Choisissez OpenRouter pour les résumés de signets, le Digest IA et les suggestions de collections et d’étiquettes.
- Recherchez un modèle OpenRouter compatible par son nom ou choisissez **Auto** pour laisser OpenRouter sélectionner un modèle pour chaque requête.
- Commencez un message dans Smartie par `/web` pour effectuer une recherche sur le Web ou lire une page avec OpenRouter.
- Utilisez OpenRouter pour rechercher des signets par leur sens. Après avoir enregistré votre clé API OpenRouter, choisissez **OpenRouter** comme méthode d’indexation, puis indexez vos signets et activez la **Recherche IA**.
- Recherchez les derniers modèles Gemini et OpenAI après avoir ajouté votre clé API. Les listes sont actualisées à chaque ouverture.
- Ouvrez l’**Historique de classification** dans les paramètres de classification de l’IA pour consulter les modifications automatiques des collections et des étiquettes. Annulez les modifications d’un signet ou de tout un lot en conservant vos modifications ultérieures.

#### Corrigé

- Correction du fond transparent lorsque le panneau Smartie est entièrement ouvert.

### Version 1.6.8 – 24 octobre 2026

#### Nouveautés

- La rubrique **Avancé** propose des tuiles facultatives dans les réglages rapides pour ouvrir un brouillon de signet, demander une synchronisation cloud avec vos réglages actuels ou masquer et afficher les bulles flottantes actuellement ouvertes.
- Raccourcis clavier facultatifs sur l’écran principal : **Ctrl+F** recherche, **Ctrl+N** ouvre la boîte de dialogue Nouveau signet et **Échap** revient en arrière. Activez le dépôt d’URL pour en vérifier une ou plusieurs avant l’enregistrement, ou choisissez **Enregistrer immédiatement les URL déposées** selon vos réglages d’enregistrement rapide.
- Le **Retour prédictif** facultatif prévisualise la navigation depuis l’écran principal et le navigateur sur les appareils compatibles.
- La **recherche expérimentale de signets par l’assistant** permet aux assistants compatibles de rechercher les signets visibles et non verrouillés lorsque l’appareil est déverrouillé. Activez-la dans Avancé. Nécessite Android 16 ou une version ultérieure et un assistant prenant en charge cette application ; activer ce réglage ne connecte pas un assistant.

#### Améliorations

- Les réglages sont mieux regroupés : Automatisation et Tasker ainsi que le geste d’actualisation approfondie se trouvent dans **Avancé** ; les options de performances d’importation et d’exportation des images personnalisées sont dans **Base de données**.
- Aide pour les autorisations des raccourcis, widgets et bulles flottantes, sans demandes supplémentaires lorsque l’accès est déjà autorisé.
- Des confirmations et des choix rapides plus clairs, avec des panneaux améliorés pour les formulaires et les contenus plus longs.
- L’assombrissement automatique des pages reste activé par défaut. L’option **Utiliser les couleurs originales de la page** du menu du navigateur permet de mémoriser une exception pour un site. En navigation privée, ces choix restent limités à la session privée.
- Les widgets de l’écran d’accueil utilisent moins de mémoire pour les images et les icônes des signets.

#### Corrigé

- Le partage d’un seul lien conserve le champ Nom du signet visible, même si le mode par lots était activé auparavant.
- Correction des échecs de synchronisation cloud avec les bibliothèques volumineuses et lors de nouvelles tentatives.
- La synchronisation cloud automatique rattrape les synchronisations manquées, réessaie en cas d’échec temporaire et conserve sa planification lorsque vous rouvrez l’application.
- Le texte des signets ne chevauche plus les images dans les widgets de l’écran d’accueil.
- Les surlignages web utilisent les couleurs du texte et du fond de la page pour rester lisibles et se mettent à jour lorsque le site passe du thème clair au thème sombre, ou inversement.

### Version 1.6.7 – 17 octobre 2026

#### Nouveautés

- Poursuivez les conversations des tâches IA dans Smartie.
- Prévisualisez la fusion et le nettoyage des étiquettes.
- Fusionnez les collections et les sous-collections correspondantes.

#### Améliorations

- Réglages IA plus clairs et commandes de rappels et de Digest simplifiées.

#### Corrigé

- Corrections des sauvegardes, restaurations, synchronisations et liens partagés.
- Corrections de confidentialité, de traduction et autres bugs.

### Version 1.6.6 – 1er octobre 2026

#### Nouveautés

- Filtrez les signets, collections, notes, étiquettes et sources par date, avec plusieurs plages de dates et la prise en charge des recherches enregistrées.
- Retrouvez des signets par thème grâce à Recherche IA, explorez les signets similaires et découvrez des groupes de thèmes et des doublons possibles.
- Posez des questions à Smartie sur votre bibliothèque avec des liens vers les sources, et enregistrez vos invites pour les réutiliser.
- Créez des tâches IA depuis Smartie ou l’écran des tâches pour effectuer des recherches immédiatement ou selon un calendrier, avec des rapports dans une conversation ou dans la tâche elle-même. Choisissez Lecture seule, ou utilisez l’accès Agent Pro pour effectuer les modifications prises en charge avec les modes Auto, Interactif ou Smart. Les notifications des tâches nécessitent également l’accès Agent Pro.
- Obtenez des idées récurrentes de recherche et d’organisation avec Agent à partir d’un échantillon de votre bibliothèque visible. Vérifiez vos centres d’intérêt et modifiez chaque consigne et calendrier avant l’enregistrement. Les idées Agent demandent une vérification avant d’appliquer les modifications.
- Organisez automatiquement les nouveaux signets avec des règles pour les collections et les étiquettes, avec aperçu et historique des actions.
- Gérez les alias et les groupes d’étiquettes, fusionnez les étiquettes sélectionnées et explorez les suggestions d’étiquettes associées.
- Utilisez OpenAI aux côtés de Gemini, choisissez les modèles par fonctionnalité IA et sélectionnez les modèles locaux Compact ou Enhanced.

#### Améliorations

- Des menus, des réglages IA et des actions Smartie plus clairs facilitent l’accès aux options courantes.
- Smartie peut poser des questions complémentaires avec des choix ou une réponse écrite pour préciser votre demande.
- Ouvrez les tâches IA directement sur leur dernier rapport, avec les détails et les exécutions précédentes accessibles séparément.
- Un nettoyage des signets plus rapide, avec une progression et des commandes de vérification plus claires.
- Les fonctionnalités IA affichent d’abord les réglages IA et la configuration de l’index, puis une liste unifiée des fonctionnalités. Recherche IA trouve les signets par leur sens grâce à la recherche sémantique.
- Les menus des signets regroupent les suggestions sous Recommandations IA. Les menus des collections proposent directement Suggérer des signets.
- Recherche IA mémorise votre mode et conserve votre requête lorsque vous changez de mode. Appuyez sur Entrée pour rechercher et suivez la progression et la reprise de l’indexation dans les réglages.
- Les rappels récurrents suivent les dates du calendrier et conservent l’heure locale choisie. Le déclenchement précis facultatif aide les rappels de signets et les alertes d’expiration à arriver à l’heure ; Android peut retarder les alertes sans cet accès ainsi que les tâches IA planifiées.

#### Corrigé

- Les totaux d’utilisation de Gemini incluent toutes les étapes d’une réponse, y compris les appels d’outils.
- La catégorisation hors ligne fonctionne lorsque l’entraînement à partir des signets est désactivé.
- La restauration ZIP rétablit les déclenchements des rappels et des expirations à venir. Le démarrage récupère également les rappels non planifiés tout en conservant les planifications fonctionnelles et les rappels déjà envoyés.

### Version 1.6.5 – 11 septembre 2026

#### Nouveautés

- Placez un marqueur sur un signet, une collection, une note, une étiquette ou une source, puis retrouvez-le plus tard tout en conservant les éléments environnants visibles.

#### Améliorations

- Les notes prennent désormais en charge jusqu’à 100 000 caractères, ce qui permet de conserver plus facilement les contenus détaillés dans une seule note.

#### Corrigé

- Le texte des tableaux Markdown ne se chevauche plus lorsqu’une note développée est affichée dans la liste des notes.

### Version 1.6.4 – 25 août 2026

#### Corrigé

- Les descriptions, noms de sites et adresses des signets ne deviennent plus invisibles dans les collections et les sélecteurs après l’ouverture de l’application depuis un raccourci. Les détails existants n’étaient pas perdus.
- La création d’une étiquette de note ne provoque plus de plantage sur les anciennes versions d’Android lorsque la fenêtre de suggestions se ferme.
- Mise à jour des composants de connexion Google pour améliorer la fiabilité avec les versions récentes des services Google Play.

### Version 1.6.3 – 16 août 2026

#### Nouveautés

- Ajoutez un widget Digest au tableau de bord pour démarrer le Digest du jour ou reprendre là où vous vous étiez arrêté.
- Copiez au format Markdown un ou plusieurs signets, ainsi que des arborescences complètes de collections.
- Choisissez comment ouvrir les signets — dans Smarter Bookmarks ou dans une application ou un navigateur compatible installé — avec priorité aux préférences du signet et aux règles du site sur la méthode d’ouverture par défaut.
- Appliquez un modèle de signet existant aux signets correspondant aux règles actuelles d’une collection intelligente, avec des réglages de modèle plus clairs et des mises à jour par lots pour les grandes bibliothèques.

#### Améliorations

- Examinez les redirections détectées par la surveillance de l’état des liens et choisissez les destinations de signets à corriger.
- Les actions du menu contextuel des collections sont regroupées dans des menus plus courts et plus clairs pour l’état, le partage, l’organisation, l’écran d’accueil et les autres actions.
- La copie Markdown et les exports de collections utilisent moins de mémoire et restent réactifs avec de grandes bibliothèques de signets.
- Une feuille de méthode d’ouverture unifiée remplace les parcours séparés d’ouverture externe ou avec une application dans les menus des signets et les écrans du navigateur. Choisissez une seule fois ou mémorisez le choix pour le signet, le site ou le réglage par défaut ; les applications indisponibles passent sans risque à la règle suivante.

#### Corrigé

- Dans le Digest, les liens de secours affichent l’adresse enregistrée au lieu de répéter le domaine lorsque les détails enrichis du signet sont indisponibles.

### Version 1.6.2 – 1 août 2026

#### Nouveautés

- Épinglez les sources RSS et Google Drive, puis réorganisez-les avec Monter et Descendre.
- Archivez les sources dont vous n’avez plus besoin et restaurez-les plus tard depuis Sources archivées.
- Interrogez Smartie sur les sources ou utilisez le mode Agent pour les ajouter, modifier, organiser, synchroniser, archiver, restaurer et supprimer via les contrôles validés de l’application.
- Choisissez Gemini 3.6 Flash pour les conversations Smartie et les actions Agent.

#### Améliorations

- Les listes de sources proposent des actions, tris, états vides et mises en page plus clairs sur les téléphones, appareils pliables et tablettes.
- La modification d’une source RSS explique mieux les adresses de sites et de flux, et valide les adresses modifiées avant la reconnexion.
- Les réponses d’outils des nouveaux modèles Gemini conservent désormais les identifiants d’appel pour fiabiliser les actions en plusieurs étapes.

#### Corrigé

- Les nouveaux modèles Gemini sélectionnés ne reviennent plus silencieusement à Gemini 2.5 Flash.
- Le passage entre les modes Ask et Agent actualise maintenant les outils disponibles tout en conservant le contexte de la conversation.
- Les anciens résultats de détection RSS ne remplacent plus une adresse ou une connexion plus récente.

### Version 1.6.1 – 29 juillet 2026

#### Nouveautés

- Réorganisez les signets, collections, signets dans les collections et notes épinglés avec Monter et Descendre.
- Configurez un tableau de bord vide en un geste avec des modèles pour l’essentiel, les statistiques de bibliothèque ou les rappels.
- Collez l’adresse d’un site lors de l’ajout d’une source RSS pour découvrir son flux RSS ou Atom déclaré.

#### Améliorations

- Les flux RSS se synchronisent maintenant de manière plus fiable grâce à des délais d’attente explicites pour les réponses lentes.
- Un flux lent ou indisponible ne retarde plus le téléchargement des autres flux, et l’analyse de secours ne télécharge plus deux fois le même flux.

#### Corrigé

- Les tableaux de bord et listes vides conservent maintenant leur état vide correct et masquent les commandes secondaires inutiles après la navigation.
- La sélection du type de source et la navigation s’affichent désormais de façon cohérente sur les téléphones compacts, les appareils pliables et les tablettes.
- Réduction de la pression mémoire pendant l’actualisation des métadonnées et l’utilisation des onglets du navigateur pour améliorer la stabilité sur les appareils à mémoire limitée.

### Version 1.6.0 – 12 juillet 2026

#### Nouveautés

- Lancez le Digest depuis des collections classiques ou intelligentes et parcourez les signets admissibles dans Catch Up, Explore et Rediscover.
- Choisissez si le Digest d'une collection inclut également les signets admissibles de ses sous-collections.

#### Améliorations

- Défilement plus fluide dans les grandes bibliothèques de signets, notamment avec des pages volumineuses et les détails des signets affichés.
- Les offres Pro mensuelle, annuelle et à vie apparaissent maintenant ensemble, avec des conditions de facturation et une gestion des offres plus claires.
- Les réglages de la base de données expliquent maintenant la différence entre les exports portables et les sauvegardes complètes destinées à la restauration.

#### Corrigé

- Amélioration des imports HTML et CSV depuis les gestionnaires de fichiers, les services cloud et les exports de navigateurs.
- Conservation des caractères spéciaux et de la hiérarchie des collections pendant l'export et l'import HTML.
- Amélioration du traitement des fichiers volumineux et de la fiabilité de la restauration des sauvegardes complètes.

### Version 1.5.9 – 7 juillet 2026

#### Nouveautés

- Filtres par étiquette dans la recherche : filtrez les signets et les notes avec des puces d’étiquettes visibles, ou saisissez des recherches exactes comme #Windows et #Inbox.

#### Sécurité

- La recherche et Connect to PC excluent désormais les signets masqués, les arborescences de collections masquées et les arborescences de collections verrouillées des résultats.

#### Améliorations

- Les puces d’étiquettes correspondantes sont surlignées dans les résultats de recherche.
- Les filtres par étiquette suivent le mode de recherche AND / OR existant.
- Les filtres de recherche se comportent maintenant de façon plus cohérente dans les Signets et les Notes.

#### Stabilité

- Correction de plusieurs plantages lors de l’ouverture des menus, des listes déroulantes, des bulles flottantes, des widgets, de la facturation et de la synchronisation en arrière-plan.
- Fiabilité améliorée de l’actualisation des widgets lorsque les données de signets ou de collections changent.
- Planification des tâches en arrière-plan améliorée sur les appareils avec des états d’autorisation inhabituels.
- La progression du chargement du navigateur intégré apparaît maintenant plus tôt sur les réseaux lents.

### Version 1.5.8 – 28 juin 2026

#### Nouveautés

- Navigateur intégré amélioré : commandes plus claires, page de démarrage utile, onglets, suggestions de recherche et accès plus rapide depuis les raccourcis.
- URLs enregistrées plus propres : supprimez facultativement les paramètres de suivi des URLs de signets lors de l’enregistrement ou de la modification.

#### Améliorations

- La navigation par onglets n’est plus en bêta et est maintenant activée par défaut.
- La recherche du navigateur inclut maintenant des suggestions du moteur de recherche et les signets enregistrés correspondants.
- Les filtres de recherche respectent mieux les champs et la portée choisis, y compris les champs de signets et les filtres de recherche des collections.
- Les images des détails de signets sont plus faciles à consulter, surtout les images verticales et les signets avec plusieurs images.
- Les listes de signets peuvent afficher des titres plus longs, et la navigation inférieure peut rester visible pendant le défilement.
- Les réglages du navigateur incluent maintenant des contrôles pour le balayage afin d’actualiser et le masquage automatique des barres du navigateur.

#### Corrigé

- Fiabilité améliorée lors de l’ouverture, de l’enregistrement, de la modification, du partage et de l’organisation des signets.
- Amélioration de la navigation dans les collections, du scan QR, des onglets du navigateur, du retour arrière et de la stabilité du navigateur intégré.

### Version 1.5.7 – 25 juin 2026

#### Nouveautés

- Surlignages dans le Digest : marquez des extraits utiles directement dans le Digest de signets pendant votre revue.
- Écoute du Digest : écoutez les éléments du Digest avec la synthèse vocale, le surlignage de suivi et l’écoute automatique.
- Attachez des notes existantes aux signets et liez les notes non attachées depuis l’écran Notes.

#### Améliorations

- Les listes de signets affichent maintenant des noms de site plus lisibles lorsqu’ils sont disponibles, au lieu de domaines bruts.
- Le Digest de signets peut afficher des icônes de source et des lignes de source plus claires, avec un accès rapide au lien original et un réglage pour masquer les libellés de source.
- Les icônes des menus contextuels sont maintenant affichées par défaut.
- Le navigateur intégré et le mode lecteur peuvent mémoriser l’endroit où vous lisiez et restaurer votre position lorsque vous rouvrez des pages.
- Détection des titres de signets améliorée sur les connexions lentes ou instables afin que les chargements de page échoués remplacent moins souvent les titres par des URL.
- Les bulles flottantes sont plus fluides lors du déplacement, de l’ancrage aux bords et de la fermeture.

#### Corrigé

- Correction de la sélection des plages de surlignage afin que les petits surlignages ne remontent plus ou ne sélectionnent plus depuis le haut du contenu.
- Correction des actions de rappel depuis les menus de signets dans le Digest et les vues de signets associées.
- Correction du plein écran pour les vidéos intégrées dans le Digest de signets.
- Correction de plusieurs plantages pouvant survenir avec les vues du navigateur, les feuilles inférieures, les réglages de synthèse vocale et les bulles flottantes.

### Version 1.5.6 – 13 juin 2026

#### Nouveautés

- Digest de signets : retrouvez vos signets enregistrés dans Catch Up, Explore et Rediscover, avec résumés, digests IA, descriptions, commentaires, images, vidéos et navigation par balayage.

#### Améliorations

- Les listes de signets et les vues de collection peuvent maintenant afficher les commentaires des signets, avec des options pour préférer les commentaires, préférer les descriptions, afficher les deux et citer les aperçus de commentaires.
- Le Digest reste à jour pendant la lecture, y compris après modification ou suppression de signets.
- Les mises à jour des signets par IA sont plus efficaces et plus fiables.
- Le Digest de signets affiche des aperçus plus riches pour les vidéos et liens multimédias enregistrés lorsqu’ils sont disponibles.
- Le Digest de signets conserve les commandes de navigation dans la zone d’action inférieure pour une vue de lecture plus claire.
- Le partage de cartes image contenant un lien peut maintenant créer un signet et conserver l’image partagée comme vignette.

#### Corrigé

- Amélioration de la modification des signets depuis le menu du navigateur intégré.
- Correction de l'édition des notes avec le clavier ouvert afin que la saisie des étiquettes et les commandes de note restent accessibles pendant la frappe.
- Correction d’un plantage lors de l’ouverture des Nouveautés sur les anciennes versions d’Android.

### Version 1.5.5 – 30 mai 2026

#### Nouveautés

- Browser Sync sort de bêta, ne nécessite plus Pro et synchronise désormais les signets Android et Chrome via Google Drive.
- Enregistrez, mettez à jour, supprimez et organisez des pages depuis l'extension Chrome.

#### Améliorations de Browser Sync

- Les changements de signets restent mieux alignés entre Android et Chrome, y compris les créations, modifications, déplacements et suppressions.
- Les signets synchronisés depuis Chrome peuvent récupérer des détails de page et des images d'aperçu plus riches lorsque disponibles.
- Les paramètres de Browser Sync rendent la configuration, l'état de synchronisation, l'historique et les options de réinitialisation plus faciles à suivre.

#### Finition Android

- Les listes et les vues en arborescence sont plus fluides, avec un meilleur défilement rapide et des mises à jour plus rapides pour la sélection, l'ouverture, la fermeture et l'épinglage.

### Version 1.5.4 – 20 mai 2026

- Corrigé : la confidentialité des collections verrouillées s'applique désormais aux sous-collections ; les signets dans une collection enfant d'une collection verrouillée sont masqués dans l'écran Signets et la recherche.
- Corrigé : les aperçus dans la corbeille (signets, notes, étiquettes et autres éléments supprimés) s'affichent à nouveau correctement au lieu d'apparaître vides.
- Amélioration : optimisation de l'utilisation de la mémoire lors du nettoyage des aperçus hors ligne pour éviter les plantages.
- Corrigé : résolution d'un plantage potentiel lors du chargement des icônes si l'application était fermée ou lors d'un changement d'écran.
- Corrigé : amélioration de la stabilité des URL pour les liens internes entre signets.

### Version 1.5.3 – 6 avril 2026

- Ajout : arrière-plans sombres plus doux pour le soir - à choisir dans Paramètres > Apparence > Arrière-plan sombre, en plus du noir pur AMOLED facultatif.
- Ajout : dans Paramètres > Collections, vous pouvez masquer la barre colorée le long du dossier ouvert dans l’arborescence ; la vue se met à jour dès que vous quittez les paramètres.
- Ajout : style de dossier Icône - grandes vignettes avec votre image ou l’icône seulement, sans collages de favoris.
- Ajout : raccourcis sur l’icône - ajouter un signet, Favoris, Collections et Notes depuis un appui long sur l’icône du lanceur ; si l’onglet visé est masqué dans les paramètres, l’app ouvre l’onglet tableau de bord lorsqu’il est activé, sinon le premier onglet principal.
- Ajout : importer depuis un fichier - ouvrir des sauvegardes et fichiers d’import (ZIP, HTML, JSON, texte, CSV) depuis le gestionnaire de fichiers, Téléchargements ou des pièces jointes ; l’app apparaît dans Ouvrir avec pour les types pris en charge.
- Amélioration : en ouvrant ou refermant des dossiers dans l’arborescence, la surbrillance reste sur le bon dossier.
- Amélioration : quand vous changez ce que la liste affiche (favoris, collections, notes, étiquettes, sources) depuis le menu en haut, l’écran se met à jour de façon plus fiable.
- Corrigé : certaines dates de favoris étaient fausses lorsque le fuseau horaire était noté comme `+0200` sans deux-points entre heures et minutes.
- Corrigé : en finnois, ukrainien, danois et slovaque, des textes mélangés sont corrigés dans toute l’application.
- Corrigé : la sauvegarde cloud automatique est reprogrammée de façon fiable après erreur et redémarrage. Voir Paramètres > Synchronisation cloud pour des conseils sur l’arrière-plan.

### Version 1.5.2 – 3 avril 2026

- Pro : Connexion au PC n'est plus en bêta — application et navigateur repensés, plus fiable, indications d'adresse locale optionnelles lorsque le réseau le permet.
- Ajout : Automatisation — enregistrer les signets dans la collection choisie depuis Tasker ou MacroDroid (voir Paramètres > Automatisation & Tasker), plus un écran avec le nom du package, les activités exportées et les extras d'intent à copier.
- Amélioration : l'application cible Android 16 (API 36) — mise à jour pour l'affichage bord à bord, la navigation « retour » prédictive et le comportement sur tablettes et grands écrans.
- Ajout : Retirer ou remplacer l'étiquette en masse sur plusieurs signets ou notes sélectionnés dans la vue des étiquettes.
- Ajout : Dupliquer une étiquette — les mêmes signets et notes liés sous un nouveau nom.
- Ajout : Tri optionnel « favoris d'abord » pour les signets (les éléments épinglés restent en haut).
- Ajout : Copier un lien interne pour chaque signet et l'ouvrir depuis les notes ou d'autres applications.
- Ajout : Commande slash dans l'éditeur de notes pour lier un signet, avec sélecteur et insertion de lien Markdown standard.
- Amélioration : les tâches Markdown dans les notes rendues — cocher/décocher est enregistré dans la note.

### Version 1.5.1 – 19 mars 2026

- Ajouté : Les images des favoris peuvent être enregistrées sur l’appareil pour des listes plus rapides et un usage hors ligne (activé par défaut). Dans les réglages, vous pouvez télécharger les images manquantes, effacer les fichiers enregistrés et suivre la progression des téléchargements.
- Ajouté : Ajouter à une collection lors de la sélection multiple de favoris à l’intérieur d’une collection (comme dans Favoris et Étiquettes).
- Corrigé : L’export HTML pour navigateurs externes n’affiche plus le même favori à la fois à la racine et dans une collection (doublons).
- Corrigé : Autres correctifs et améliorations des performances.

### Version 1.5.0 – 7 mars 2026
- Ajouté : Styles de dossiers de collection  -  affichez les collections avec des mises en page d'images à la une, vitrine ou galerie (Options d'affichage > Style de dossier)
- Ajouté : Images de collection personnalisées  -  définissez une image personnalisée par collection à partir de votre galerie ou en collant l'URL d'une image
- Ajouté : Collages d'images automatiques  -  les collections sans image personnalisée affichent les images des favoris sous forme de collages dynamiques
- Ajouté : Les favoris dans les collections verrouillées sont désormais masqués de la liste principale, de la recherche et d'autres vues pour une confidentialité renforcée
- Ajouté : Partager en carte  -  générez une carte image stylisée avec titre, description, domaine et temps de lecture pour partager vos favoris sur les réseaux sociaux
- Corrigé : Plusieurs plantages lors de l'utilisation de l'app en arrière-plan ou à l'ouverture des liens sur certains appareils.
- Corrigé : L'import HTML ne supprime plus un seul dossier de premier niveau  -  les favoris des fichiers avec un dossier sont maintenant placés dans la bonne collection.
### Version 1.4.9 – 20 février 2026
- Smartie : Discutez en fils, ajoutez du contexte avec @ (favoris, dossiers, tags), joignez des images ou fichiers, arrêtez en cours de réponse et voyez les réponses s'afficher en direct. IA plus rapide et fiable, meilleure utilisation de votre quota.
- Smartie : Choisissez son comportement  -  Auto, Interactif ou Smart. Gérez tags, notes et dossiers sans étapes supplémentaires. Messages de quota et d'erreur plus clairs.
- Collections intelligentes : NOT sur un groupe fonctionne désormais correctement, les résultats correspondent à l'exclusion définie.
- L'icône de l'app suit le thème de votre fond d'écran sur Android 13+ (icônes thématiques).
- Vous pouvez maintenant définir une langue différente pour l'app dans les paramètres système Android (langue par application).
### Version 1.4.8 – 16 janvier 2026
- Interface utilisateur : Ajout d’une navigation en bas de l’écran, alternative aux onglets, avec une option « Plus » pour accéder à d’autres onglets.
- Signets : Ajout de la possibilité de supprimer les images des signets depuis le menu contextuel et l’écran d’édition.
- Articles : Amélioration de la lecture hors ligne : les articles se chargent plus rapidement et fonctionnent mieux sans connexion Internet.
- Interface utilisateur : Amélioration du positionnement de la barre de recherche et de la visibilité de la barre d’outils.
- Performances : Chargement plus rapide et défilement plus fluide dans toute l’application.
- Signets : Ajout d’une option pour enregistrer automatiquement les URL résolues (destination finale après redirection).
### Version 1.4.7 – 6 janvier 2026
- Correction : Disparition des puces de navigation et impossibilité de cliquer sur les collections après l’actualisation des métadonnées des favoris
### Version 1.4.6 – 31 décembre 2025
- Pro : Synchronisation du navigateur – Synchronisez vos favoris entre l’extension Chrome et votre appareil Android.
- Pro : Synchronisation du navigateur – Les modifications sont automatiquement synchronisées dans les deux sens, pour que vos favoris soient toujours à jour.
- Collections intelligentes : Chargement plus rapide lors de l’ouverture de dossiers contenant plusieurs collections intelligentes.
- Paramètres : Ajout d’une option de réinitialisation de la base de données avec confirmation pour plus de sécurité.
- Balises : ajout de la prise en charge des couleurs pour les balises avec des couleurs de puce et des préférences de contour personnalisables
- Signets : ajout d'un champ de commentaire pour stocker des notes et des informations supplémentaires pour chaque signet
- Interface utilisateur : performances de rendu optimisées des signets et des balises, disposition améliorée des balises avec superpositions de sélection, présentations améliorées des vues de collection et chargement plus rapide des images.
### Version 1.4.5 – 15 décembre 2025
- Synchronisation cloud : Ajout d’une fonctionnalité de gestion du stockage cloud permettant de visualiser la taille de stockage actuelle et de réinitialiser les données cloud afin d’accélérer les opérations de synchronisation.
- Synchronisation cloud : Correction des problèmes de gestion des fichiers sur Android 16 (API 36) pour une fiabilité accrue.
- Synchronisation cloud : Optimisation de l’utilisation de la mémoire lors des opérations de sauvegarde et de restauration.
- Exportation PDF : Exportation des collections au format PDF avec une structure hiérarchique, prise en charge Unicode et URL de signets cliquables.
- Exportation/Importation : Correction d’un problème d’exportation/importation SQL avec les URL contenant des caractères spéciaux (virgules, parenthèses, sauts de ligne) grâce à l’encodage des URL.
### Version 1.4.4 – 11 décembre 2025
- Exportation de collections : Ajout d'une fonctionnalité d'exportation pour les collections, compatible avec les formats HTML, JSON, TXT et CSV. Les exportations incluent toutes les collections imbriquées et peuvent être partagées ou enregistrées.
- Exportation de collections : Les collections intelligentes exportent désormais tous les signets correspondants selon leurs règles lors du partage ou de l'exportation.
- Exportation de collections : Les images personnalisées des signets sont désormais incluses dans les exportations HTML et JSON sous forme de chaînes encodées en base64.
- Correction d'un problème d'importation de fichiers SQL : les notes contenant du code SQL avec des sauts de ligne finaux ne s'importaient pas correctement à partir des exportations ZIP.
### Version 1.4.3 – 2 décembre 2025
- Collections intelligentes : Ajout de la logique OU, des conditions NON et du regroupement de règles pour des règles de collections intelligentes plus puissantes et flexibles.
- Correspondance des noms de collection : Nouvelle option de règle permettant de faire correspondre les collections par nom ou nom de sous-collection, ce qui rend les collections intelligentes résilientes lorsqu'elles sont supprimées et recréées.
- Correction des problèmes de blocage et de performance en mode grille dans les collections : l'affichage en grille est désormais fluide et réactif.
- Navigateur intégré : Ajout de la prise en charge de l'orientation paysage pour les vidéos en plein écran et amélioration du chargement des pages Web grâce à une meilleure gestion des erreurs et à la prise en charge du contenu mixte.
### Version 1.4.2 – 22 novembre 2025
- Surveillance de l'état des signets (Pro) : Vérifie automatiquement l'accessibilité des signets et détecte les liens brisés grâce à des indicateurs visuels, une option Wi-Fi uniquement et une fréquence configurable.
- Navigation par onglets (bêta) : Prise en charge de plusieurs onglets dans WebView pour une navigation et une expérience de navigation améliorées. (Activez cette fonctionnalité dans les Paramètres de Comportement pour commencer.)
- Modèles de signets : Créez des modèles réutilisables avec des étiquettes, des collections et des statuts préremplis pour une création de signets rapide. (Activez cette fonctionnalité dans les Paramètres de Signets pour commencer.)
- Filtre BROKEN : Filtrez les signets par état de santé dans les collections intelligentes et les filtres de recherche, en conservant cet état lors de l'exportation/importation
- Améliorations des performances et de la stabilité
### Version 1.4.1 – 13 novembre 2025
- Corbeille : Performances améliorées et correction des plantages avec les grands ensembles de données, ajout de la pagination et d’indicateurs de chargement
- Correction du partage multiple d’URL depuis d’autres applications
- Stabilité et performances de l’application améliorées
### Version 1.4.0 – 9 novembre 2025
- Sauvegardes régulières (Pro) : Sauvegardez automatiquement vos favoris à intervalles réguliers. Prise en charge de plusieurs formats (ZIP, JSON, HTML, Texte, CSV) et politiques de conservation configurables.
- Interface utilisateur : Toutes les boîtes de dialogue ont été modernisées avec des composants en bas de l’écran et la possibilité de les fermer par glissement pour une meilleure expérience mobile.
- Sauvegarde/Restauration ZIP : Correction de la perte de formatage des notes : les sauts de ligne dans les titres et le corps des notes sont désormais correctement conservés.
- Icônes de collection : Ajout de la prise en charge des symboles Material pour les icônes de collection et organisation de ces icônes par catégorie avec options de développement/réduction et conservation des préférences.
- Collections : Les noms de collection prennent en charge des options d’affichage configurables (Bref, Court, Long) via les paramètres du menu.
- Étiquettes : Correction de la présélection des étiquettes lors de la modification des favoris ou des notes.
- Collections intelligentes : Correction d’un plantage et de l’affichage du nom de collection manquant lors de la modification des règles avec le champ « Collection ou sous-collection ».
- Sources : Correction d’un problème de téléchargement de fichiers synchronisés avec Google Drive.
- Partage : Correction de l’affichage de la boîte de dialogue de partage qui mélangeait le titre et l’URL.
### Version 1.3.7 – 2 novembre 2025
- Collections intelligentes : Filtres améliorés avec prise en charge des expressions régulières, opérateurs de négation (ne contient pas, ne commence pas par, ne se termine pas par) et correspondance collection/sous-collection.
- Import/Export : Correction des problèmes d’importation JSON et HTML, ajout d’une option de sauvegarde de base de données ZIP pour une restauration complète des données.
- Collections : Ajout d’une fonctionnalité copier-coller pour dupliquer les collections sans les déplacer.
- Récupération des métadonnées : Récupération des métadonnées : Extraction des métadonnées améliorée pour certains sites web.
- Interface utilisateur : Correction du problème d’affichage des boutons d’action de date d’expiration sur les petits écrans.
### Version 1.3.6 - 17 octobre 2025
- Collections intelligentes : correction d'un problème d'édition où le champ de collection s'affiche vide au lieu de la collection précédemment sélectionnée
- Collections intelligentes : empêchez la création de collections intelligentes dans d'autres collections intelligentes pour éviter les dépendances circulaires
- Collections intelligentes : ajoutez une règle de collection intelligente pour les signets croisés (liens entrants ou sortants)
- Signets liés : ajoutez une fonctionnalité de relations imbriquées (Pro) pour afficher une profondeur de relation illimitée
- Recherche : restaurez les termes de recherche enregistrés dans la barre de recherche lors du chargement des recherches enregistrées
- Traductions : traductions allemandes et japonaises améliorées avec plus de 100 corrections
### Version 1.3.5 - 19 septembre 2025
- Paramètres : Remplacements par signet pour les clics et les sélections de navigateur
- Navigation : Option « Retourner deux fois pour quitter » pour éviter toute fermeture accidentelle de l'application
- Affichage : Prise en charge des découpes d'affichage (encoches) en mode paysage
- Interface utilisateur : Option pour limiter l'extension de l'arborescence à un élément par niveau
- Paramètres : Réorganisation avec un nouvel onglet « Collections » et une catégorisation améliorée
- Assistance : Nouvel écran d'assistance avec dons optionnels via Google Play Billing
- Collections : Suppression configurable avec interface utilisateur intelligente et comptage des signets
### Version 1.3.4 - 31 août 2025
- Avantages : Signets de page - Enregistrez des positions spécifiques dans les pages web pour une navigation et une consultation rapides
- Lecteur d'articles amélioré avec styles et tailles de police
- Nouveau mode sombre AMOLED pour des arrière-plans noirs
- Amélioration de la cohérence et des éléments de l'interface utilisateur
### Version 1.3.3 - 5 août 2025
- Nouveau : Assistant IA (Smartie) - Discutez avec l'IA pour rechercher, organiser et gérer vos favoris naturellement. Inclut les modes Demander et Agent (Pro)
- Interface utilisateur améliorée avec des icônes actualisées, des messages d'état vides plus clairs et un design visuel optimisé
- Fonctionnalités IA améliorées avec prise en charge étendue des modèles (Gemini 2.0 Flash-Lite, 2.5 Flash-Lite, 2.5 Flash, 2.5 Pro), options de résumé personnalisables et suivi des statistiques d'utilisation
### Version 1.3.2 - 25 juillet 2025
- Correction d'un problème où les exportations HTML avaient « 0 » comme titre
### Version 1.3.1 - 21 juillet 2025
- Nouveauté : Ajout du tri personnalisé
- Nouveauté : Réorganiser les éléments par glisser-déposer en mode tri personnalisé
- Nouveauté : Réinitialiser le tri personnalisé à n'importe quel type avec options avancées (Pro)
- Interface utilisateur améliorée avec améliorations du menu
- Correction : Menu du mode d'action Partager et Copier pour les signets dans l'onglet Collections
### Version 1.3.0 - 10 juillet 2025
- Nouveauté : Ajout de Dropbox comme fournisseur de synchronisation cloud aux côtés de Google Drive
- Corrections : Corrections de bugs et améliorations de performances
### Version 1.2.9 - 29 juin 2025
- Corrections de bugs et autres améliorations
### Version 1.2.8 - 20 juin 2025
- Ajout de la fonctionnalité de liens entre signets pour créer des liens entre signets apparentés
- Ajout de nouvelles traductions : Čeština, Dansk, Suomi, 한국어, Slovenčina et Ukrainka
- Ajout de la possibilité de sélectionner des images personnalisées lors de la création de signets
- Correction de la recherche dans d'autres vues de signets pour permettre le filtrage par tags et collections
### Version 1.2.7 - 7 juin 2025
- Ajout de la possibilité de rechercher dans le contenu des favoris avec les correspondances mises en évidence (Pro)
- Réorganisation du menu des favoris en groupes logiques pour un accès plus facile
- Ajout d'un indicateur visuel indiquant si les favoris contiennent du contenu consultable
- Amélioration des performances et de la fiabilité de l'actualisation des métadonnées des favoris
- Correction des favoris n'affichant pas les dernières modifications lors de la synchronisation cloud
### Version 1.2.6 - 24 mai 2025
- Ajout d'une option permettant de remplacer les doublons lors de l'importation de données
- Amélioration de la fonctionnalité d'importation CSV
### Version 1.2.5 - 11 mai 2025
- Corrections de bugs de la mise à jour précédente, notamment concernant la modification des signets et la sélection d'une collection dans le menu déroulant.
- Le menu déroulant des collections est désormais consultable.
### Version 1.2.4 - 10 mai 2025
- Ajout de la recherche en texte intégral et de la recherche de contenu (Pro)
- Optimisation des exportations et importations de données
- Optimisation de l'utilisation de la mémoire et de la réactivité de l'application
### Version 1.2.3 - 3 mai 2025
- Importation de base de données améliorée avec mises à jour de progression, prise en charge des fichiers volumineux et commentaires plus clairs
### Version 1.2.2 - 1er mai 2025
- Avantages : Ajout de rappels de favoris récurrents avec une fonctionnalité améliorée
- Ajout d'un outil pour effacer les rappels de favoris expirés
- Mise à jour du modèle d'IA Gemini vers Flash 2.0
- Ajout d'une option pour supprimer les notifications toast de synchronisation cloud
- Ajout d'une fonctionnalité d'actualisation approfondie dans les paramètres de comportement
- Autres corrections de bugs et améliorations de performances
### Version 1.2.1 - 28 avril 2025
- Ajout de la création de signets et d'un signet aléatoire dans l'onglet Collections
- Correction du problème de saccades du navigateur lors du défilement
- Correction de l'écrêtage des étiquettes de collection lors du déplacement de collections ou de l'ajout de signets
- Autres correctifs et améliorations de l'interface utilisateur
### Version 1.2.0 - 19 avril 2025
- Nouveauté : Ajout de fonctionnalités de surlignage et d’annotation de texte dans le navigateur intégré et le mode article
- Ajout d’un mode lecture au navigateur intégré pour faciliter la lecture des articles en supprimant les distractions et en optimisant la mise en page du texte
- Refonte de l’interface utilisateur avec une navigation et une hiérarchie visuelle améliorées
- Ajout de commandes de redimensionnement d’images dans l’onglet « Favoris » pour une meilleure personnalisation visuelle
### Version 1.1.9 - 7 avril 2025
- Ajout de sections dédiées dans les Paramètres pour présenter l'application et les fonctionnalités Pro
- Ajout d'une interface d'intégration pour aider les nouveaux utilisateurs à démarrer
- Pro : Connexion au PC améliorée avec une interface moderne
- Correction des latences causées par les mises à jour récentes
- Correction de divers bugs et amélioration des performances
### Version 1.1.8 - 4 avril 2025
- Ajout d'un type d'image personnalisé pour les signets : image par défaut du système, image principale ou favicon
- Correction des signets de la vue Collection pour permettre la modification groupée des balises
- Correction des mises à jour de l'interface utilisateur lors de la modification des options d'affichage
- Correction d'un problème où les importations HTML ignoraient les widgets du tableau de bord
### Version 1.1.7 - 31 mars 2025
- Exportation de base de données HTML améliorée pour une meilleure compatibilité avec les navigateurs externes
- Ajout de la prise en charge de la sauvegarde des paramètres de l'application
- Ajout groupé des balises
- Correction des problèmes de récupération des métadonnées pour certaines URL
- Correction de divers bugs et améliorations de l'interface utilisateur (balises, menus contextuels, etc.)
### Version 1.1.6 - 28 mars 2025
- Vitesse et ergonomie améliorées pour une expérience plus fluide
- Performances améliorées lors du développement et de la réduction des éléments de l'arborescence de collection
### Version 1.1.5 - 24 mars 2025
- Ajout d'une nouvelle arborescence pour l'onglet Collections
- Correction d'un problème où les signets ajoutés aux collections masquées n'étaient pas masqués
### Version 1.1.4 - 14 mars 2025
- Ajout d'un outil pour gérer les favoris inactifs et d'un autre pour supprimer les doublons
- Ajout d'une option dans les paramètres de comportement pour utiliser une image pour les raccourcis des favoris au lieu du favicon, si disponible
- Réactivation de la protection automatique pour une sécurité et une confidentialité renforcées
### Version 1.1.3 - 7 mars 2025
- Ajout d'un fond blanc pour les raccourcis de collection ajoutés à l'écran d'accueil
- Correction du chemin d'accès qui ne s'affiche pas correctement pour les collections ouvertes via un raccourci
- Ajout d'un nouveau paramètre de comportement pour autoriser les raccourcis de collection en double
### Version 1.1.2 - 21 février 2025
- Ajout de la prise en charge de la création de raccourcis de collection sur l'écran d'accueil
- Introduction d'une disposition de grille plus petite pour les collections afin de réduire la taille des icônes
- Diverses corrections de bugs et améliorations des performances
### Version 1.1.1 - 13 février 2025
- Prise en charge bêta introduite pour les collections en tant que widgets d'écran d'accueil Android (peut présenter des problèmes de stabilité)
- Options de collection mises à jour pour inclure « Ajouter à l'écran d'accueil » (Android 8+)
### Version 1.1.0 - 28 janvier 2025
- Nouveau : Ajout d'une fonctionnalité de recherche enregistrée pour enregistrer et réutiliser les recherches
- Pro : Mise à jour des règles de collecte intelligente avec des conditions supplémentaires pour un filtrage amélioré
### Version 1.0.9 - 20 janvier 2025
- Application mise à jour pour cibler Android 15 (SDK 35)
### Version 1.0.8 – 10 janvier 2025
- Nouveau : Ajout de la possibilité de capturer et de sélectionner plusieurs images de signets
- Corrigé : résolution d'un problème lié au déplacement de plusieurs collections
- Autres corrections de bogues et améliorations
### Version 1.0.7 – 24 décembre 2024
- Nouveau : ajout d'une nouvelle option « Partager... » pour les signets afin d'inclure non seulement l'URL, mais également des métadonnées supplémentaires
- Nouveau : ajout de la prise en charge de la sélection d'icônes de matériaux remplis lors de la création ou de la modification de collections
- Processus de synchronisation cloud optimisé
- Autres corrections de bogues et améliorations
### Version 1.0.6 - 22 décembre 2024
- Nouveau : ajout de la prise en charge de la sélection des icônes de matériaux lors de la création ou de la modification de collections
- Introduction d'une vue en grille décalée facultative pour l'affichage des signets
- Ajout d'une option dans le paramètre Comportement pour gérer l'exportation d'images personnalisées
- Correction des problèmes avec les listes de balises affichant le mauvais type de vue dans la mise en page compacte
- Correction de la recherche de signets qui ne fonctionnait pas dans l'onglet Collections
### Version 1.0.5 – 30 novembre 2024
- Nouveau : ajout d'une mise en page compacte pour les collections, les signets, les notes et les balises
- Mise à jour des options d'affichage de la liste des signets pour tout masquer sauf le titre
- Problèmes résolus avec la vue de collection lors du déplacement des signets
- Correction d'un bug où la navigation dans la collection revient toujours par défaut à la racine lorsque le tableau de bord était désactivé
### Version 1.0.4 – 23 novembre 2024
- Nouveau : Ajout de l'onglet Sources pour synchroniser les signets avec Google Drive ou RSS
- Pro : fonctionnalité Corbeille implémentée
- Nouveau : Ajout de la sauvegarde et de la restauration des fichiers TXT et CSV
- Mise à jour des vues des signets et des collections
### Version 1.0.3 - 22 octobre 2024
- Nouveau : Ajout d'un widget d'analyse du tableau de bord pour suivre les statistiques des applications et afficher les signets expirés (Pro)
- Mise à jour de l'application pour utiliser le titre des URL (si disponible) lorsqu'elles sont partagées à partir d'applications externes
- Ajout de fonctionnalités d'édition par lots aux signets et d'options pour effacer ou réinitialiser les métadonnées
- Correction d'un bug avec les statuts personnalisés qui ne s'affichaient pas dans l'interface utilisateur
- Dispositions de cartes et de grilles optimisées pour les collections, les signets et les notes, en particulier sur les appareils dotés de grands écrans
### Version 1.0.2 – 1 octobre 2024
- Nouveau : les signets peuvent désormais être regroupés par domaine et par date de création
- Ajout de la reclassification de l'IA pour les signets existants ou importés
- Ajout d'un filtre de recherche pour rechercher dans une collection et ses sous-collections
### Version 1.0.1 – 19 septembre 2024
- Nouveau : mise à jour de la boîte de dialogue Nouveau signet pour scanner les codes QR
### Version 1.0.0 – 17 septembre 2024
- Pro : ajout de fonctionnalités d'édition à la fonction Se connecter au PC
- Suppression de la période de base de 20 ans pour l'achat unique
- Mise à jour de la couleur de la barre de navigation pour correspondre au thème de l'application
- Ajout de l'expiration du lot aux signets
### Version 0.9.9 – 25 août 2024
- Ajout de traductions supplémentaires - العربية, Bahasa Indonesia et Português
- Problème résolu avec les filtres de recherche lorsqu'aucune requête n'est saisie
- Vues Web optimisées et bulles flottantes pour de meilleures performances
- Implémentation optimisée du chargement des favicons
- Corrections de bugs et autres améliorations
### Version 0.9.8 - 20 août 2024
- Classification IA réorganisée en tant que sous-ensemble de fonctionnalités IA
- Ajout d'un modèle LLM optionnel : Gemini 1.5 Flash. Des clés API sont requises pour utiliser ce modèle
- Vous pouvez désormais sélectionner un modèle IA, configurer la classification IA et configurer la synthèse IA
- Prise en charge continue du classificateur d'URL naïf intégré.
### Version 0.9.7 – 16 août 2024
- Ajout de la traduction en chinois
- Ajout de la synthèse vocale (TTS) pour la lecture d'articles
- Nouvelle option dans les paramètres de comportement pour désactiver le partage anonyme des statistiques d'utilisation des applications
### Version 0.9.6 – 5 août 2024
- Interface utilisateur des collections mise à jour
- Paramètre d'apparence mis à jour pour afficher les icônes des options du menu de débordement et des éléments du menu contextuel
- Ajout d'options de menu de tri et d'affichage lors de l'affichage des signets et des notes attachés à une balise
- Mise à jour de l'action de clic par défaut du signet dans les paramètres pour inclure une option de copie dans le presse-papiers
- Mise à jour de la récupération des métadonnées pour x.com
### Version 0.9.5 – 25 juillet 2024
- Mise à jour de la boîte de dialogue Nouveau signet pour définir l'expiration du signet
- Pro : notifications d'expiration des signets
- Mise à jour de la boîte de dialogue Nouveau signet pour épingler un signet en haut de la liste
- Ajout d'une nouvelle option dans les paramètres des favoris pour mettre à jour un favori existant s'il existe déjà
### Version 0.9.4 – 21 juillet 2024
- Ajout d'opérateurs de recherche avancés (Exact Match, Exclude, Regex) pour affiner les résultats de recherche
- Ajout de filtres de recherche booléens (AND, OR) pour spécifier les relations entre les termes de recherche
- Lancement d'une chaîne Telegram pour recueillir des commentaires et soutenir le projet

### Version 0.9.3 – 11 juillet 2024
- Mise à jour de la boîte de dialogue Nouveau signet pour mémoriser son dernier état
- Ajout d'options de tri de signets distinctes pour l'onglet Collections
- Ajout d'une option dans les paramètres des signets pour définir un format de date et d'heure personnalisé pour la liste des signets
- Ajout d'une option dans les paramètres d'apparence pour afficher le nombre total d'éléments de la liste
### Version 0.9.2 – 10 juin 2024
- Pro: Mise à jour des règles des collections intelligentes pour filtrer les signets par balises, collection, statut, titre de note, contenu de note, nombre d'ouvertures et date de dernière ouverture.
- Ajout de « Nombre d'ouvertures » et « Date de la dernière ouverture » à la liste des options de tri des signets
- Éléments de signet mis à jour pour avoir des compteurs facultatifs pour le nombre de fois ouverts, le nombre de notes attachées au signet et d'autres métadonnées du site Web.
- Corrections de bugs et autres améliorations
### Version 0.9.1 – 17 mai 2024
- Cohérence améliorée des vues de signets, des listes déroulantes et des menus
### Version 0.9.0 – 15 avril 2024
- Ajout de traductions supplémentaires - Deutsch, Italiano, 日本語, Русский et Türkçe
### Version 0.8.13 – 9 avril 2024
- Ajout de la possibilité de déplacer des collections et des signets dans les collections
- Ajout d'outils pour supprimer les collections vides et les signets en double des collections
- Description ajoutée aux collections
### Version 0.8.12 – 26 mars 2024
- Option ajoutée dans les paramètres de comportement pour définir les onglets actifs et les options d'intention partagée
- Ajout de plus d'options d'affichage à la liste de l'onglet Collections
- Vue Grille mise à jour pour les collections
### Version 0.8.11 – 10 mars 2024
- Correction d'un bug avec les collections n'affichant pas les signets lorsque la pagination est désactivée
### Version 0.8.10 – 3 mars 2024
- Ajout d'une fonctionnalité de pagination expérimentale pour limiter les éléments récupérés à 1 000 par page (activée par défaut dans les paramètres d'apparence)
- Pro : taille de récupération de pagination personnalisée comprise entre 1 et 1 000
- Ajout de la recherche de correspondance EXACTE lorsque la requête est placée entre guillemets doubles
- Corrections de bugs et autres améliorations
### Version 0.8.9 – 3 mars 2024
- Pro : Ajout d'une option facultative de verrouillage par code PIN en plus du verrouillage de l'écran pour les collections (configurable dans les paramètres de sécurité)
- Ajout du mode incognito ou privé lors de l'utilisation du navigateur intégré à l'application
- Ajout de filtres de recherche supplémentaires pour rechercher dans une collection et filtrer par titre de signet, URL, description et domaine.
- Ajout d'un menu contextuel aux collections affichées dans la liste des signets pour effectuer certaines opérations lorsque vous cliquez dessus
- Corrections de bugs et autres améliorations
### Version 0.8.8 – 19 février 2024
- Ajout de la possibilité de copier un favicon, un domaine, une image, des balises et un statut à partir d'un autre signet
- Ajout d'une option dans les paramètres des signets pour afficher le titre et la description des signets sur une seule ligne
- Correction d'un problème d'importation et d'exportation d'énormes données JSON provoquant des plantages
- Correction de crashs qui se produisent lors de la modification des signets
### Version 0.8.7 – 18 février 2024
- Ajout d'un achat unique pour Pro
- Pro : Collections verrouillées
- Ajout de la possibilité de masquer les collections et les signets
### Version 0.8.6 – 11 février 2024
- Nouvelle option pour enregistrer et ouvrir le signet lorsqu'il est partagé à partir d'applications externes
- Mise à jour de l'apparence et de la convivialité de l'interface utilisateur des collections
- Ajout de la possibilité de définir la couleur de la collection
- Ajout d'une option dans Paramètres pour mémoriser le dernier onglet d'interface utilisateur sélectionné
### Version 0.8.5 – 25 janvier 2024
- Nouveau : Ajout de la possibilité de définir des images de signets personnalisées
- Nouveau : ajout de couleurs et de capacités d'annulation/rétablissement aux notes
- Nouveau : Ajout d'une option pour définir la manière dont les métadonnées des favoris doivent être actualisées automatiquement
- Added optional divider to Bookmarks list view options
- Ajout d'une option dans Paramètres pour annuler la synchronisation cloud
- Corrections de bugs et autres améliorations
### Version 0.8.4 – 17 décembre 2023
- Nouveau : signets dynamiques pouvant être mis à jour en fonction de critères spécifiés
- Correction d'un problème avec le préfixe https:// lorsque des signets avec différents schémas d'URL sont modifiés
- Corrections de bugs et autres améliorations
### Version 0.8.3 – 9 décembre 2023
- Filtres de recherche mis à jour dans la liste des signets et des notes pour inclure « Non tagué » et « Tagué »
- Ajout de « Aléatoire » à la liste des options de tri
- Ajout de « Utilisation » et « Dernière utilisation » à la liste des options de tri des balises
- Correction de crashs causés par des modifications apportées aux services de premier plan sur Android 14+
### Version 0.8.2 – 6 novembre 2023
- Ajout d'une option dans les paramètres des favoris pour activer le mode Article/Lecteur (si disponible)
- Marquage automatique IA mis à jour pour hiérarchiser les mots-clés du contenu des favoris
### Version 0.8.1 – 3 novembre 2023
- Nouvelle option dans Paramètres pour classer automatiquement les signets à l'aide de l'IA
- Mise à jour de la boîte de dialogue Nouveau signet pour utiliser les collections ou balises suggérées lors de la récupération des métadonnées
- Ajout d'une option pour afficher les collections dans la liste des favoris 'Afficher les options' (les collections sont désormais affichées par défaut)
- Widget de recherche du tableau de bord mis à jour pour inclure la liste de signets lors de la recherche
- Corrections de bugs
### Version 0.8.0 – 17 octobre 2023
- Nouveau : onglet d'interface utilisateur du tableau de bord avec des widgets pour une expérience personnelle améliorée
- Fonctionnalité de statut de signet terminée
- Migration terminée vers le thème Material Design 3
- Corrections de bugs
### Version 0.7.7 – 20 septembre 2023
- Statut de signet ajouté (Travail en cours)
- Pro : Statuts personnalisés (Travail en cours)
### Version 0.7.6 – 29 août, 2023
- Options de signets mises à jour pour inclure « Ouvrir dans le navigateur »
- Ajout d'une option dans les paramètres de Signet pour configurer « Ouvrir dans le navigateur »
### Version 0.7.5 – 25 août 2023
- Nouveau : ouvrir les signets sous forme de bulles flottantes (nécessite l'autorisation SYSTEM_ALERT_WINDOW)
- Corrections de bogues et autres améliorations
### Version 0.7.4 – 16 août 2023
- Mise à jour de la boîte de dialogue Nouveau signet pour inclure un titre personnalisé, des balises facultatives et le mode batch
- Les balises et le mode batch dans la boîte de dialogue Nouveau signet sont désormais facultatifs
- Options de favoris mises à jour pour inclure 'Ajouter à l'écran d'accueil'
### Version 0.7.3 – 14 août 2023
- Ajout d'une option pour utiliser le favicon comme image dans la liste des signets Options d'affichage
- Ajout d'un favicon facultatif au domaine dans la liste des signets
- Corrections de bogues et autres améliorations
### Version 0.7.2 – 16 juin 2023
- Ajout de fonctionnalités Pro pour soutenir le développement continu
- Pro : connexion au PC (bêta)
- Pro : Collections intelligentes
- Pro : Rappels
- Corrections de bogues et autres améliorations
### Version 0.7.1 – 23 février 2023
- Ajout d'une option dans les paramètres de la boîte de dialogue Nouveau signet pour mémoriser les dernières balises utilisées
- Amélioration de la validation des URL lors de l'enregistrement à partir d'applications externes
- Interface utilisateur de dialogue mise à jour pour ajouter des signets à la collection
- Corrections de bogues et autres améliorations
### Version 0.7.0 – 12 décembre 2022
- Nouveau : vous pouvez désormais synchroniser vos données sur plusieurs appareils
### Version 0.6.9 – 14 novembre 2022
- Nouveau : paramètres d'application réorganisés
- Ajout de la prise en charge d'autres langues
- Ajout de la traduction initiale pour le français et l'espagnol
- Ajout du journal des modifications en français
### Version 0.6.8 – 4 novembre 2022
- Aperçu amélioré de l'image de signet de certains fichiers courants ou types MIME
- Amélioration des performances de l'affichage Web personnalisé dans l'application
### Version 0.6.7 – 22 octobre 2022
- Amélioration des performances de recherche
- Options de signet mises à jour pour inclure 'Actualiser les métadonnées'
- Corrections et améliorations des performances
### Version 0.6.6 – 10 octobre 2022
- Nouveau : thème Material Design 3
- Ajout d'options dans les paramètres pour utiliser les couleurs de Material You (Android 12+)
- Améliorations de l'interface utilisateur et corrections de bogues
### Version 0.6.5 – 8 octobre 2022
- Ajout d'une nouvelle disposition de carte et de grille pour la liste des signets
- Ajout d'une nouvelle disposition de grille pour la liste des collections
- Mise à jour des options d'affichage de la liste des signets et des collections
- Corrections et améliorations des performances
### Version 0.6.4 – 28 septembre 2022
- Ajout d'une nouvelle disposition de puce pour la liste des étiquettes
- Ajout d'une nouvelle disposition de grille pour la liste des notes
- Ajout d'un bouton pour développer/réduire le contenu de la liste des notes
### Version 0.6.3 – 24 septembre 2022
- Nouveau : notes mises à jour pour prendre en charge Markdown
- Ajout d'une option dans les paramètres pour modifier le comportement des signets et des notes
- Ajout d'une option dans les paramètres pour modifier l'apparence des étiquettes pour les signets et les notes
### Version 0.6.2 – 19 septembre 2022
- Nouveau : Étiquettes de signet
- Nouveau : onglet d'interface utilisateur pour gérer les étiquettes
- Fonctionnalité de recherche mise à jour
- Ajout d'une option de menu pour dupliquer la note
- Corrections et améliorations des performances
### Version 0.6.1 – 30 août 2022
- Ajout d'une sélection de gamme d'articles
- Corrections de bogues et autres améliorations
### Version 0.6.0 – 27 août 2022
- Ajout de la prise en charge de plusieurs signets et adresses IP
- Ajout de la prise en charge des signets avec différents schémas d'URL
- Mise à jour de la boîte de dialogue Nouveau signet pour coller à partir du presse-papiers
### Version 0.5.14 – 5 juillet 2022
- Ajout d'un signet aléatoire
### Version 0.5.13 – 16 juin 2022
- Corrections de bogues et autres améliorations
### Version 0.5.12 – 26 mai 2022
- Nouvelle option pour verrouiller l'application au démarrage à l'aide du verrouillage de l'écran de l'appareil (si défini)
- Ajout de la prise en charge pour afficher la confirmation lors de l'archivage ou de la suppression d'éléments
- Ajout du support pour annuler la dernière action
### Version 0.5.11 – 12 mai 2022
- Mise à jour de l'action de clic par défaut du signet dans les paramètres pour inclure l'option d'ouverture avec d'autres applications
### Version 0.5.10 – 6 mai 2022
- Corrections de bogues et autres améliorations
### Version 0.5.9 – 26 avril 2022
- Fonctionnalité de recherche améliorée
- Nouvelle option pour marquer comme favori lors de l'ajout d'un signet ou d'une collection
### Version 0.5.8 – 26 mars 2022
- Les signets, les collections et les notes peuvent désormais être épinglés
- Nouvelle option dans les paramètres pour spécifier la collection par défaut pour enregistrer les signets
- Ajout du journal des modifications
### Versions 0.5.0–0.5.7 – 21 mars 2022
- Ajout d'une option dans les paramètres pour actualiser les métadonnées des signets
- Ajout d'une option dans les paramètres pour utiliser l'onglet personnalisé Chrome pour l'aperçu de l'application (si disponible)
- Ajout d'une option pour créer une nouvelle collection lors de l'ajout d'un nouveau signet
- Corrections de bogues et autres améliorations
### Version 0.4.8 – 14 mars 2022
- Corrections de bogues
### Versions 0.4.0–0.4.7 – 9 mars 2022
- Ajout de la prise en charge des collections imbriquées
- Interface utilisateur des notes mise à jour
- Corrections de bogues
### Versions 0.3.2–0.3.10 – 17 novembre 2021
- Performance améliorée
- Ajout d'un défilement rapide
- Navigateur intégré à l'application mis à jour
- Importation mise à jour des signets à partir de sources externes
- Corrections de bogues
### Versions 0.2.7–0.3.1 – 23 octobre 2021
- Notes et étiquettes ajoutées
- Fonctionnalités d'importation et d'exportation mises à jour
### Versions 0.1.6–0.2.6 – 2 octobre 2021
- Première version
### Versions 0.1.4–0.1.5 – 27 septembre 2021
- Version bêta initiale
