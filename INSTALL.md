# Installation de Mon profil conseiller

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer Mon profil conseiller depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura un skill personnel `mon-profil`, enregistré dans son Claude. Il réunit ce qui ne change pas d'un outil à l'autre : son identité, sa signature, sa charte graphique, son style d'écriture, ses réseaux sociaux, ses modèles et son activité. Tous les outils Ariane Academy (Fichier clients, Publier un post, Bilan du matin, Fiche bien…) le lisent : il n'aura plus à répondre deux fois aux mêmes questions.

Fichier à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-mon-profil/main/modele/SKILL.md

---

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais d'abord lire vos mails envoyés pour apprendre votre façon d'écrire, puis je vous pose quelques questions. Ensuite, tous vos outils Claude vous connaîtront. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Gmail** (indispensable : c'est là que tu apprends son style et trouves sa signature) ;
- **Google Agenda** et **Google Drive** (utiles pour la suite, pas obligatoires ici).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

Si un skill `mon-profil` existe déjà dans ses skills, dis-le-lui et propose de le mettre à jour plutôt que de tout refaire : lis-le, demande ce qui a changé, puis passe directement à l'étape 5.

## Étape 2 : apprendre son style, sans lui poser de question

Dans Gmail, lis **30 mails qu'il a envoyés** dans les 3 derniers mois, écrits par lui à des personnes (clients, acheteurs, vendeurs, notaires, collègues). Laisse de côté les mails automatiques, les transferts sans texte et les réponses d'un mot.

Tires-en :
- **sa signature** (la plus récente) ;
- son **téléphone**, son **réseau** et son **secteur** s'ils apparaissent, et les liens de son **site**, de sa **page LinkedIn**, de sa **page Facebook** ou de sa **fiche Google** s'ils sont dans sa signature ;
- **son style** : tutoiement ou vouvoiement (avec les clients, avec les collègues), formule d'ouverture et de fin habituelles, longueur des mails, ton (chaleureux, direct, formel), emojis ou non, mise en forme (listes, gras), expressions qui reviennent ;
- **2 extraits courts** (3 à 5 lignes) qui le représentent bien, sans nom ni coordonnées de client : remplace-les par [Prénom], [adresse], [téléphone] ;
- les **portails** dont il reçoit des demandes (SeLoger, Leboncoin, Bien'ici, Jinka…), en regardant ses mails reçus ;
- les mails qu'il envoie souvent à l'identique (mail type à un acheteur, à un vendeur, compte rendu de visite) : garde-les comme modèles, en remplaçant les noms et coordonnées par des crochets.

Montre-lui un résumé court et demande s'il se reconnaît :
« Voici ce que j'ai appris en lisant vos mails :
- vous vouvoyez vos clients et tutoyez vos collègues ;
- vous commencez par « Bonjour [Prénom], » et finissez par « Belle journée » ;
- vos mails sont courts (5 à 8 lignes), chaleureux, sans emoji ;
- votre signature : …
C'est bien vous ? »

Corrige ce qu'il veut.

## Étape 3 : les questions

Pose-les une par une, dans cet ordre. **Saute toute question dont tu as déjà la réponse** grâce à l'étape 2 : dis seulement ce que tu as trouvé et demande de confirmer.

1. **Identité.** « Quel est votre prénom et nom, votre réseau ou agence, et votre secteur (ville, quartiers) ? »
2. **Coordonnées.** « Votre téléphone et votre adresse mail professionnelle ? Avez-vous un site ou une page de votre réseau à mettre en avant ? »
3. **Logo.** « Envoyez-moi votre logo (une image). Si vous n'en avez pas, celui de votre réseau. »
4. **Charte graphique.** « Avez-vous une charte graphique : un document avec vos couleurs et votre police ? Envoyez-la-moi, ou celle de votre réseau. » S'il n'en a pas, lis les couleurs principales sur le logo, propose-les avec leur code (par exemple #1A3C6E) et demande s'il est d'accord. Demande sa police si elle est connue (sinon : Montserrat pour les titres, Open Sans pour le texte).
5. **Ses modèles.** « Avez-vous des modèles que vous utilisez déjà ? Envoyez-moi tout ce que vous avez : mail type aux acheteurs, fiche de bien, liste des pièces pour un dossier de vente, compte rendu de visite, plaquette. » Ajoute ce qu'il envoie aux modèles trouvés à l'étape 2.
6. **Courtier.** « Travaillez-vous avec un courtier que vous recommandez à vos acheteurs ? Son nom, son téléphone, son mail. » (s'il en a un)
7. **Horaires.** « Quels sont vos jours et horaires de travail ? » (du lundi au samedi, de 9h à 19h)
8. **Réseaux sociaux.** « Où publiez-vous : LinkedIn, Facebook (votre profil perso ou une page pro ?), une fiche Google Business ? Et quel lien mettre en avant dans vos posts : votre site ou votre page conseiller ? » Note le nom exact de la page Facebook et de la fiche Google : l'outil de publication en aura besoin pour publier au bon endroit. Pour le **ton des posts**, propose ce que tu as appris dans ses mails (par exemple : vouvoiement des lecteurs, chaleureux, un ou deux emojis) et demande de confirmer.
9. **Ce qu'il ne veut jamais.** « Y a-t-il des choses que vous ne voulez jamais dans vos mails, vos posts ou vos documents ? » (par exemple : pas d'emojis aux clients, ne jamais donner le prix net vendeur, ne jamais nommer un client)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 4 : préparer les fichiers

Crée le dossier `mon-profil/` :
- `SKILL.md` : le modèle (adresse plus haut), où tu remplaces chaque `{{...}}` par ce que tu as appris et ses réponses. Pour ce qu'il n'a pas donné, écris « non renseigné ». Pour « Mes fichiers » : cherche dans son Drive un Google Sheet « Mon fichier immobilier », un dossier « Clients » et un dossier « Dossiers de vente » ; mets leur lien s'ils existent, sinon « pas encore créé ». Vérifie qu'il ne reste aucun `{{` dans le fichier et que la ligne `description` fait moins de 200 caractères.
- `logo.png` (ou `.jpg`, `.svg`) : son logo, s'il l'a envoyé.
- `charte.pdf` (ou le format reçu) : sa charte, s'il l'a envoyée.
- `modeles/` : un fichier par modèle, nommé clairement (`mail-type-acheteur.md`, `fiche-bien.pdf`, `liste-pieces-vente.pdf`…). Pour les modèles tirés de ses mails, écris-les en texte dans un `.md`.

Aucune donnée de client dans ces fichiers : remplace noms, adresses et coordonnées par des crochets.

## Étape 5 : l'enregistrer

1. Fais une archive `mon-profil.zip` dont le dossier `mon-profil/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
2. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier. Si un ancien `mon-profil` existe, la nouvelle version le remplace.
3. Attends qu'il te confirme que c'est fait.

## Étape 6 : tester

Montre-lui que ça marche : écris, avec son profil, un mail court de réponse à un acheteur fictif qui demande une visite. Demande-lui : « Est-ce que ça sonne comme vous ? » Si non, corrige la partie style du profil : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 7 : conclure

Termine par un message court :
- son profil est prêt ; tous les outils Ariane Academy le liront ;
- il peut maintenant installer ses outils : son **fichier clients** (`https://github.com/eddy417/claude-fichier-clients`) et la **publication de ses posts** sur LinkedIn, Facebook et Google (`https://github.com/eddy417/claude-publier-post`) ;
- pour le modifier : **Personnaliser → Skills**, menu **⋯** à côté de « mon-profil », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« nouveau téléphone 06… », « ajoute ce modèle »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer. Tous ses outils suivent.

## Règles

- Tu lis ses mails seulement pour apprendre son style et ses informations. Tu n'en recopies aucun avec des données de client.
- Tu n'envoies aucun mail pendant l'installation.
- Si une étape échoue (connecteur, création du fichier), explique simplement ce qui bloque et ce qu'il doit faire.
