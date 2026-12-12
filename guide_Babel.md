---
title: "Babel : un wiki conceptuel avec Claude"
subtitle: "Wiki documentaire et index sémantique : principes, construction, installation"
lang: fr-FR
---

# Comment lire ce document

| Partie | Contenu | Pour qui |
|---|---|---|
| 1. Comprendre | les principes, le fonctionnement, les limites | vous |
| 2. Vos dossiers et vos documents | ce que vous préparez, ce que Claude construit autour | vous |
| 3. Installation, pas à pas | sept étapes, avec les messages à envoyer | vous |
| 4. Au quotidien | les formules courantes et des exemples | vous |
| 5. Facultatif : le travail collaboratif | écrire avec Claude, si vous le souhaitez | vous |
| 6. Cahier des charges | la construction détaillée et les programmes | **Claude** (vous pouvez le lire, vous n'avez rien à y faire) |

Partout, deux mentions disent qui agit : **VOUS** et **CLAUDE**.

**Babel** est le nom du dossier, et de tout ce qu'il contient : vos documents, le wiki, l'index. Il se range dans votre dossier racine, à côté de vos projets, sans y toucher.

**En une phrase :** vous déposez vos documents tels qu'ils sont dans deux dossiers, vous parlez à Claude, et il fait le reste.

Rien ici n'est figé. Les dossiers, les noms, les listes de valeurs sont un point de départ qui a fait ses preuves ailleurs, sur un corpus de plusieurs centaines de fiches. Babel doit prendre la forme de votre travail, pas l'inverse.

# 1. Comprendre

## Le problème

Au fil des années s'accumulent des livres, des articles, des notes, des images, des brouillons. On sait qu'on a lu quelque chose, mais plus où ; on refait un raisonnement déjà fait ; un lien entre deux lectures anciennes ne se fait jamais. Une conversation avec une intelligence artificielle n'y change rien à elle seule : elle oublie d'une séance à l'autre et parle de mémoire.

Babel répond par deux objets complémentaires, qui restent sur votre ordinateur.

## Le wiki : la mémoire de ce que l'on a compris

Des documents rangés ne savent rien les uns des autres. On y cherche, on retrouve des passages, mais il faut chaque fois relire, comparer, juger, et ce travail disparaît avec la conversation. **Le wiki le conserve.** C'est un ensemble de fiches courtes, reliées entre elles, que Claude écrit et tient à jour sous votre contrôle : un **LLM-wiki**.

### Les sources et les concepts

Tout repose sur deux sortes de fiches.

- **La fiche de source porte sur un seul document.** Elle rend fidèlement ce qu'affirme ce livre, cet article, cette archive, cette image, en séparant ce que dit l'auteur de ce que vous en tirez. Une fois écrite, elle bouge peu.
- **La fiche de concept porte sur une idée, à travers tous les documents.** Aucun texte ne la contient telle quelle : elle naît de la confrontation des sources. Elle définit, rapproche, oppose, et laisse ouvertes les questions qui le restent. Chaque lecture nouvelle peut la modifier.

La première répond à « que dit ce texte ? », la seconde à « qu'en disent les textes, dans leurs accords et leurs désaccords, et qu'en pensons-nous ? ».

Les liens vont dans les deux sens. Un document nourrit plusieurs concepts ; un concept réunit des documents qui s'ignorent : un traité, un poème, une photographie, une de vos notes. De ce croisement sort ce qu'aucun document ne disait seul : une parenté, un désaccord, un manque. La fiche de source garde la preuve, la fiche de concept porte la réflexion, et l'on peut toujours remonter de l'une à l'autre pour vérifier.

D'autres fiches complètent ce dispositif : **les personnes et les œuvres**, mais aussi les collectifs, les lieux, les événements et les institutions ; et **les thèses**, des affirmations que l'on peut contester.

### À quoi cela sert

Le wiki est une structure que l'on interroge au cours d'un travail de recherche ou de création. Sa fonction centrale est de conceptualiser : comprendre les documents et en tirer des idées nommées et définies. On l'interroge sur ces idées, les concepts, sur leurs sources et sur les relations entre eux.

Autour de ce travail, quatre autres fonctions.

- **Conserver** : ce qui a été compris reste disponible d'une séance à l'autre.
- **Relier** : des documents étrangers les uns aux autres se rejoignent par les concepts.
- **Confronter** : chaque nouvel apport est mesuré aux concepts déjà formés, qu'il confirme, nuance, contredit ou oblige à refondre.
- **Attribuer** : chaque idée garde son origine, un auteur, vous ou le dialogue.

Le wiki n'est donc pas un catalogue de résumés. Il s'étoffe à l'usage : quand une question fait apparaître un lien, ce lien est écrit dans les fiches. Les documents eux-mêmes ne sont jamais modifiés. Vous pouvez parcourir le wiki sans Claude, avec un éditeur gratuit comme Obsidian, qui affiche les liens et leur graphe.

## Le RAG : retrouver par le sens

**RAG** signifie *Retrieval-Augmented Generation*, « génération augmentée par la recherche » : avant de répondre, Claude va chercher des passages dans vos documents et s'appuie sur eux.

La recherche s'appuie sur un **index sémantique** :

1. chaque texte est découpé en extraits d'un paragraphe environ ;
2. un petit modèle, qui tourne sur votre ordinateur, traduit chaque extrait en une liste de nombres représentant son sens ;
3. votre question est traduite de la même façon, et l'on retient les extraits les plus proches.

On retrouve ainsi un passage sur « la capture du regard » en demandant « comment la publicité détourne l'attention », sans aucun mot commun. Le modèle choisi comprend de nombreuses langues : une question en français peut ramener un texte anglais ou italien.

**Un piège à connaître.** Ces modèles ne lisent qu'une longueur limitée de chaque extrait et ignorent le reste *sans le signaler*. Des extraits trop longs donnent un index qui paraît complet et qui ne couvre qu'une petite partie des textes. Les programmes de Babel découpent en conséquence, et un programme d'épreuve permet de le vérifier. **CLAUDE** s'en charge.

## Comment les deux travaillent ensemble

| | Le wiki | L'index sémantique |
|---|---|---|
| Contient | des fiches rédigées, reliées, typées | tous les textes, découpés |
| Répond à | « Qu'en savons-nous ? Qu'en pensons-nous ? » | « Où est-il question de cela ? » |
| Force | structure, liens, jugement | exhaustivité, rapprochements imprévus |
| Faiblesse | ne contient que ce qu'on y a mis | ne juge rien, peut manquer un passage |

L'ordre de consultation va du plus élaboré au plus brut :

1. le **catalogue** et les **liens** des fiches ;
2. la recherche sémantique **dans les fiches** ;
3. la recherche sémantique **dans les textes**, pour citer exactement ;
4. le **web**, quand Babel ne suffit pas.

Et le mouvement revient : ce qu'on trouve en 3 ou en 4 enrichit les fiches.

## Au départ, puis au fil du temps

Vous déposez d'emblée tout votre fonds. **CLAUDE** l'indexe, puis fait les fiches de tous les documents. Ensuite, chaque nouveau document est indexé et fiché à son arrivée. Un premier fonds important demande du temps et consomme une part notable de votre abonnement ; si une limite est atteinte, Claude reprend là où il s'était arrêté.

## Les limites, sans détour

- Claude peut se tromper, y compris dans une fiche. Toute citation destinée à paraître se vérifie dans le document original.
- La recherche sémantique manque parfois ce qui est là. « Je n'ai rien trouvé » ne veut pas dire « cela n'existe pas ». Pour un nom ou une expression exacte, demandez aussi une recherche par mots.
- Ce que Claude dit de ses connaissances générales doit être distingué de ce qui vient de Babel. Exigez cette distinction.

# 2. Vos dossiers et vos documents

## L'arborescence complète

`Babel` est un dossier placé dans votre dossier racine. Tout ce qui le concerne y est rangé. La colonne de droite dit qui crée.

```
votre dossier racine/
├── CLAUDE.md                 le vôtre, qui reçoit quelques lignes
├── vos projets/              inchangés
└── Babel/                                                        VOUS
    ├── sources/              les originaux, jamais modifiés      VOUS
    │   ├── moi/                                                  VOUS
    │   │   ├── publications/                                     suggestion
    │   │   ├── traductions/                                      suggestion
    │   │   ├── notes/        notes de recherche, carnets         suggestion
    │   │   ├── cours/        pédagogie                           suggestion
    │   │   ├── projets/      dossiers artistiques                suggestion
    │   │   └── archives/     lettres, entretiens, documents      suggestion
    │   └── autres/                                               VOUS
    │       ├── textes/       livres, articles, entretiens        suggestion
    │       ├── images/       archives iconographiques            suggestion
    │       └── audiovisuel/  sons, films, transcriptions         suggestion
    ├── textes/               versions texte des documents        CLAUDE
    ├── wiki/                                                     CLAUDE
    │   ├── index.md          le catalogue
    │   ├── log.md            journal des ajouts
    │   ├── sources/          une fiche par document
    │   ├── concepts/         idées et thèses
    │   └── entities/         personnes, œuvres, lieux
    ├── outils/               les programmes                      CLAUDE
    ├── index_semantique/     l'index (on n'y touche pas)         CLAUDE
    ├── journal/              compte rendu des séances            CLAUDE
    ├── CLAUDE.md             les règles de Babel                 CLAUDE
    └── a_trouver.md          les documents qui manquent          CLAUDE
```

## VOUS : ce que vous préparez

Ne faites rien pour l'instant : ces gestes sont repris dans l'ordre à la partie 3.

1. Dans votre dossier racine, créer `Babel`, puis dedans `sources`, puis `moi` et `autres`.
2. **Copier** (ne pas déplacer) vos documents dans `moi` et `autres` : tout votre fonds.
3. Les sous-dossiers ci-dessus sont des suggestions. Si vos documents sont déjà rangés autrement, copiez vos dossiers tels quels.
4. **Ne rien renommer, ne rien convertir.** Tous les formats courants vont : PDF, Word, Pages, texte, EPUB, pages web, images.

**La seule décision qui vous revient : « à moi » ou « aux autres ».** Elle gouverne tout le reste, et Claude ne peut pas toujours la deviner.

- **`sources/moi`** : tout ce qui est à vous. D'abord ce que vous avez écrit, traduit, conçu : c'est votre pensée et votre style, et Claude s'en sert pour savoir ce que vous avez déjà dit et apprendre votre manière d'écrire. Ensuite ce que vous détenez sans en être l'auteur : lettres reçues, entretiens, archives. Claude note qui les a faits, pour ne pas vous les attribuer.
- **`sources/autres`** : les œuvres publiées des autres. Claude les cite, les résume, les discute, sans les confondre avec vos positions.
- Une **traduction** de vous est à la fois votre texte et celui d'un autre. Rangez-la dans `moi/traductions` ; l'original va dans `autres`, et Claude relie les deux.
- Un doute ? Mettez dans `autres` et dites-le.

## CLAUDE : ce qu'il fait de vos documents

- il les convertit en texte, sans toucher aux originaux ;
- il construit et tient à jour l'index ;
- il écrit, **nomme**, classe et relie les fiches (les noms des fiches et des fichiers qu'il télécharge lui-même suivent la forme `année-auteur-titre court` ; vos fichiers gardent leurs noms) ;
- il tient le catalogue et le journal, et contrôle la cohérence ;
- il repère les documents que vous ajoutez ensuite, et les traite.

## Images, sons, films

L'index ne lit que du texte. **CLAUDE** donne donc à chaque image (ou série cohérente) un fichier compagnon de même nom suivi de `.md` :

```
sources/autres/images/atlas-planche12.jpg
sources/autres/images/atlas-planche12.jpg.md
```

Ce fichier contient l'auteur, la date, la provenance, la situation des droits, puis **une description** (ce qu'on voit, les inscriptions, le contexte) et, à part, les rapprochements et interprétations. **VOUS** corrigez la description et apportez ce que l'image ne dit pas (provenance, date, droits). Pour un son ou un film : une transcription ou un relevé, avec des repères de temps.

## Droits et confidentialité

- **CLAUDE** note sur chaque fiche la situation des droits (« domaine public », « tous droits réservés », « communiqué à titre privé »…).
- **Tout ce que vous posez dans `sources/` est indexé.** L'index est privé et reste sur votre ordinateur.
- Les documents restent sur votre ordinateur, et l'index est calculé sur place. En revanche, **ce que Claude lit pour vous répondre est transmis à Anthropic**. **VOUS** : pour des documents sensibles (inédits d'autrui, correspondance, données personnelles), décidez avant de les déposer, et vérifiez les réglages de confidentialité de votre compte.

## Les règles de Babel : `CLAUDE.md`

C'est le fichier le plus important. **Vous n'avez jamais à l'ouvrir ni à y écrire.** Il y en a deux :

- **`Babel/CLAUDE.md`** contient les règles de Babel. **CLAUDE** le rédige après vous avoir interrogé (étape 5 de la partie 3) ; son modèle est en 6.2.
- **Le `CLAUDE.md` de votre dossier racine** reste le vôtre. Claude vous propose d'y ajouter quelques lignes, pour savoir où trouver les règles de Babel quand vous l'appelez.

Les règles s'enrichissent avec l'usage : quand **VOUS** corrigez Claude ou exprimez une préférence, demandez-lui d'en faire une règle, et c'est lui qui l'inscrit.

# 3. Installation, pas à pas

Suivez les sept étapes dans l'ordre. Ne passez à la suivante que lorsque la précédente est finie.

**Il faut :** l'application Claude, avec un abonnement qui comprend Claude Code, un Mac avec 5 Go libres et internet. (Sous Windows ou Linux la démarche est la même, Claude adaptera les commandes, mais elle n'a pas été essayée.)

| Étape | Où | Ce que vous faites | À la fin, vous avez |
|---|---|---|---|
| 1 | Finder | créer les dossiers | `Babel/sources/moi` et `autres`, vides |
| 2 | Finder | copier vos documents | tout votre fonds dans `Babel/sources/` |
| 3 | Finder | copier ce guide | le guide dans `Babel` |
| 4 | Claude | envoyer le message 1 | les outils installés |
| 5 | Claude | envoyer le message 2 | les règles de Babel |
| 6 | Claude | envoyer le message 3 | tout le fonds interrogeable |
| 7 | Claude | envoyer le message 4 | les fiches |

## Étape 1 — créer les dossiers (Finder)

Dans votre dossier racine (celui où Claude travaille déjà), créer un dossier nommé exactement `Babel`, dedans un dossier `sources`, et dedans deux dossiers : `moi` et `autres`.

Si vous n'avez pas encore de dossier racine dans Claude, créez-en un, par exemple dans Documents, puis créez `Babel` dedans.

Si vous le souhaitez, ajoutez des sous-dossiers pour classer. C'est facultatif : vous pouvez aussi n'en créer aucun, ou garder vos propres dossiers et les copier tels quels à l'étape 2.

```
Babel/sources
├── moi
│   ├── publications
│   ├── traductions
│   ├── notes
│   ├── cours
│   └── projets
└── autres
    ├── textes
    ├── images
    └── audiovisuel
```

## Étape 2 — copier vos documents (Finder)

Copier (touche Option enfoncée en les glissant) tous vos documents dans `Babel/sources/moi` et `Babel/sources/autres`, comme expliqué dans la partie 2. Seul ce qui est copié là entre dans Babel.

## Étape 3 — copier ce guide (Finder)

Copier le fichier `guide_Babel.md` dans `Babel`, à côté du dossier `sources`, et **l'y laisser** : Claude y revient en cas de doute.

```
Babel
├── guide_Babel.md
└── sources
    ├── moi        (vos documents)
    └── autres     (les documents des autres)
```

## Étape 4 — installer les outils

Dans l'onglet **Code**, envoyer le message 1. Claude installe les outils, crée les autres dossiers et les programmes, puis vérifie. Lisez chaque demande avant de l'accepter. Si le Mac demande votre mot de passe, vous seul le tapez.

**Message 1**

```
Lis en entier le fichier Babel/guide_Babel.md, puis construis Babel comme
le décrit sa partie 6. Fais tout toi-même. Avant chaque installation ou
téléchargement, dis-moi en une phrase ce que c'est et attends mon accord.
Ne déplace, ne modifie et ne renomme rien en dehors de Babel. Propose-moi
les lignes à ajouter à mon CLAUDE.md et attends mon accord. Termine en
vérifiant que tout fonctionne.
```

## Étape 5 — faire connaissance

Envoyer le message 2 et répondre aux questions. Claude écrit les règles de Babel.

**Message 2**

```
babel: pose-moi, une par une, les questions dont tu as besoin pour écrire
les règles de Babel : qui je suis, mes langues, mes projets, mes champs
de recherche, ma manière de travailler. Puis écris Babel/CLAUDE.md et
montre-le-moi.
```

## Étape 6 — rendre le fonds interrogeable

Envoyer le message 3. La première fois peut durer longtemps : laissez l'ordinateur allumé.

**Message 3**

```
babel: inventorie Babel/sources/. Dis-moi ce qu'il y a, ce qui pose
problème (scans, formats, doublons). Puis convertis tout en texte et
construis l'index. Ne fais pas encore de fiches.
```

## Étape 7 — faire les fiches

Envoyer le message 4. Relisez de près les cinq premières fiches, car leur qualité fixe celle des suivantes. Claude fait ensuite toutes les autres.

**Message 4**

```
babel: fais d'abord les fiches de cinq documents variés et montre-les-moi, pour
que je corrige le style. Puis fais les fiches de tous les autres, sans
me demander de les choisir. Tiens la liste de ce qui reste, pour pouvoir
reprendre après une interruption.
```

L'installation est terminée.

# 4. Au quotidien

**Un nouveau document** se copie directement dans `Babel/sources/moi` ou `Babel/sources/autres`, puis vous dites `babel: mets à jour`. Claude repère ce qui est nouveau, en extrait le texte, écrit les fiches et met l'index à jour. Il ne surveille pas le dossier de lui-même : il regarde quand vous le lui demandez.

Sauvegardez votre dossier racine (Time Machine suffit) : avec le temps, le wiki devient ce que vous avez de plus précieux. Évitez un dossier synchronisé en continu (iCloud, Dropbox), qui peut abîmer l'index. Facultatif : installer Obsidian et ouvrir `Babel` comme « coffre », pour feuilleter le wiki et voir ses liens.

## Les quatre formules

Toutes commencent par `babel:`. C'est ce mot qui dit à Claude d'utiliser Babel ; sans lui, il travaille comme d'habitude.

| Vous dites | Il se passe |
|---|---|
| `babel: bonjour` | Claude relit les règles de Babel et dit où en est le travail |
| `babel: mets à jour` | les nouveaux documents de `sources/` sont repérés, indexés, fichés |
| `babel: …` | réponse tirée de Babel, avec les fiches utilisées |
| `babel: ciao` | compte rendu, mise à jour, points en suspens |

## Interroger les textes (le RAG)

Vous n'avez pas besoin de nommer le RAG : Claude consulte les fiches, puis cherche par le sens. Pour interroger le RAG directement, demandez de chercher **dans les textes**.

| Vous voulez | Vous dites |
|---|---|
| des passages sur un thème, même sans les mots | « babel: cherche dans les textes, par le sens, ce qui parle de la lenteur du geste » |
| un terme ou un nom exact | « babel: cherche le mot "disponibilité" dans les textes » |
| ce que les fiches en disent déjà | « babel: d'après les fiches, que savons-nous de ce concept ? » |
| des citations à reprendre | « babel: donne les passages exacts, avec le document » |

## Exemples de demandes

Vous parlez normalement, après le mot `babel:`. Claude choisit les outils. Les exemples qui suivent combinent le sens (l'index) et la structure (les fiches et leurs liens).

**Retrouver**

- « babel: où ai-je déjà écrit sur la lenteur du geste, même sans employer le mot ? »
- « babel: Quels textes, toutes langues confondues, parlent d'une attention sans objet ? »
- « babel: J'ai lu une page sur un jardinier qui n'intervient pas. Retrouve-la. »

**Écrire un livre ou un article**

- « babel: Fais l'état de ce que Babel contient sur l'écologie de l'attention, en séparant mes thèses de celles des autres. »
- « babel: Voici mon paragraphe. Qui, dans mes sources, dirait le contraire ? »
- « babel: Qu'est-ce que j'ai publié là-dessus, et en quoi mon texte actuel s'en écarte-t-il ? »
- « babel: Vérifie chaque citation de ce chapitre contre les originaux. »

**Traduire**

- « babel: Comment ai-je traduit ce terme dans mes traductions précédentes ? Donne les passages en regard. »
- « babel: Ouvre une fiche concept pour ce mot intraduisible, avec les choix des autres traducteurs présents dans Babel et les miens. »
- « babel: Y a-t-il chez cet auteur d'autres emplois de cette image ? »

**Créer et explorer des concepts**

- « babel: Quelles idées de Babel sont proches sans être reliées ? Propose trois rapprochements, et dis ce qui les sépare. »
- « babel: Ce que j'appelle ici "disponibilité" : est-ce un concept déjà nommé ailleurs ? »
- « babel: Mets cette intuition à l'épreuve : arguments pour, objections, ce qu'il faudrait lire. »

**Imaginer des actions artistiques**

- « babel: Dans les archives d'images, trouve des gestes de cueillette. Rapproche-les des textes sur l'attention. »
- « babel: Quels artistes de mes fiches ont travaillé avec le public comme matériau ? Qu'est-ce qu'aucun n'a tenté ? »
- « babel: Construis un atlas : douze documents, images et textes, et l'ordre qui fait apparaître un problème. »

**Enseigner**

- « babel: Prépare une séance de deux heures sur ce concept : un document à regarder, un texte court à lire, un exercice. »
- « babel: Quelles fiches forment un parcours pour quelqu'un qui découvre ce champ ? Propose un ordre de lecture. »

**Chercher de nouvelles références**

- « babel: Trouve ce qui existe en accès libre sur ce sujet depuis cinq ans, et dis-moi ce qui ajoute à ce que j'ai. »
- « babel: Ce livre cite un article que je n'ai pas. Cherche-le. »

**Entretenir**

- « babel: Qu'est-ce qui manque à Babel sur ce sujet ? Ajoute à `a_trouver.md`. »
- « babel: Cherche les contradictions entre les fiches sur ce thème. »
- « babel: Quelles fiches reposent seulement sur un résumé ou un commentaire ? »
- « babel: Depuis un mois, qu'avons-nous ajouté, et qu'est-ce que cela change à mes thèses ? »

Ces exemples ne bornent rien. Babel sert aussi à préparer une exposition, un dossier de candidature, une conférence, une correspondance.

# 5. Facultatif : le dossier de travail collaboratif

*Vous pouvez ignorer cette partie. Babel tel que décrit jusqu'ici est complet sans elle : on y dépose des documents, on les interroge, on construit le wiki.*

Vous pouvez aussi **écrire avec Claude**. Un dossier `Babel/travaux/` sert alors d'espace partagé : **VOUS** et **CLAUDE** y écrivez. `sources/` contient ce qui est fait et que personne ne modifie ; `travaux/` contient ce qui est en train de se faire.

```
Babel/travaux/
└── <projet>/              un dossier par projet
    ├── regles_de_style.md
    └── archive/           les versions précédentes
```

Vous choisissez la part laissée à Claude, projet par projet : relire et vérifier seulement, proposer un plan ou une variante, ou écrire vraiment à deux.

**Un exemple, parmi d'autres : un livre à deux voix.**

1. Vous discutez du chapitre : ce qu'il doit dire, avec quels matériaux de Babel.
2. L'un de vous écrit un premier jet, vous ou Claude.
3. Vous annotez dans Word, avec le suivi des modifications et des commentaires.
4. Claude accepte vos corrections, répond à vos commentaires, et propose ses changements de la même façon.
5. Et ainsi de suite, jusqu'à ce que le chapitre tienne. Chaque version est conservée.

De vos corrections, Claude tire des **règles de style** qu'il relit avant d'écrire. Les idées nées en route deviennent des fiches du wiki, marquées `collaborative`. Le même dossier convient à une traduction, un cours ou le dossier d'une exposition.

**Pour l'activer, envoyez à Claude :**

```
babel: je veux travailler avec toi sur un projet : [titre, en deux
phrases]. Crée le dossier Babel/travaux/ pour ce projet et ajoute à
Babel/CLAUDE.md les règles du travail collaboratif décrites dans la
partie 5 du guide. Puis demande-moi comment nous nous répartissons
l'écriture.
```

**Les règles que Claude ajoute alors à `Babel/CLAUDE.md` :**

- N'écrire dans un texte que sur ordre explicite. Une question ou un commentaire n'est pas un accord.
- Avant de régénérer un document déjà remis, reprendre les changements de l'auteur ; si le fichier est ouvert, demander de l'enregistrer et de le fermer.
- Réviser en mode suivi ; archiver chaque version ; `archive/` n'est pas indexé.
- Après chaque retour, noter les règles de style qui s'en dégagent.

# 6. Cahier des charges — pour Claude

*Tout ce qui suit s'adresse à Claude. Vous n'avez rien à y faire.*

## 6.1 Installation

**Toutes les commandes se lancent depuis le dossier racine**, et désignent Babel par `Babel/…`. Rien, en dehors de `Babel`, ne doit être créé, modifié ou déplacé, à la seule exception des lignes ajoutées au `CLAUDE.md` de la racine après accord.

1. Outils de base. Vérifier Homebrew (sinon guider son installation depuis brew.sh ; il demande le mot de passe, que seule la personne tape), puis :

```bash
brew install python@3.12 poppler pandoc
```

2. Environnement Python de Babel :

```bash
python3.12 -m venv Babel/.venv
```

```bash
Babel/.venv/bin/pip install chromadb==1.5.9 sentence-transformers==5.6.0 pyyaml
```

Ces numéros de version sont ceux qui ont été essayés. N'en changer qu'en relançant `eprouver.py`.

3. Arborescence (ce que la personne a mis dans `Babel/sources/` ne bouge pas) :

```bash
mkdir -p Babel/sources/{moi,autres} Babel/{textes,outils,journal} Babel/wiki/{sources,concepts,entities}
```

4. Écrire dans `Babel/outils/` les six programmes de la section 6.8, à l'identique.
5. Créer `Babel/CLAUDE.md` (modèle 6.2), `Babel/wiki/log.md` (un titre), `Babel/a_trouver.md` (un titre).
6. Proposer d'ajouter au `CLAUDE.md` de la racine (le créer s'il n'existe pas) les lignes ci-dessous, et attendre l'accord :

```markdown
## Babel (wiki de connaissance)
Pour tout message commençant par « babel: », lire Babel/CLAUDE.md et le suivre.
```

7. Vérifier : créer une courte note d'essai dans `Babel/sources/moi`, lancer les programmes `extraire.py`, `indexer.py`, `chercher.py`, `controler.py`, puis supprimer la note d'essai et réindexer. La première indexation télécharge le modèle (environ 500 Mo) : demander l'accord.

## 6.2 Modèle de `Babel/CLAUDE.md`

À compléter avec les réponses de la personne, puis à enrichir à chaque correction.

```markdown
# Babel : règles

## Qui je suis
[Recherche, écriture, traduction, art, pédagogie, autre. Langues de travail,
champs de recherche, projets en cours.]

## Mes exigences
- Réponds en français, sauf demande contraire.
- Distingue toujours ce qui vient de Babel de ce qui vient de tes connaissances
  générales.
- N'invente jamais une référence, une citation, une page. Si tu ne sais pas, dis-le.
- Toute citation est vérifiée dans le texte original avant d'être donnée.
- Ne modifie jamais un texte que j'écris sans que je l'aie demandé. Une question
  n'est pas un accord. Propose, puis attends.
- Ne modifie, ne renomme, ne déplace et ne supprime aucun fichier de
  Babel/sources/, ni rien que tu n'aies créé. Ajouter est permis.
- En dehors de Babel, ne touche à rien.
- Ne télécharge rien et n'envoie rien à l'extérieur sans mon accord.
- Fais tout toi-même : ne me demande pas de nommer, classer ou convertir.

## Commandes (lancées depuis le dossier racine)
Babel/.venv/bin/python Babel/outils/extraire.py
Babel/.venv/bin/python Babel/outils/indexer.py
Babel/.venv/bin/python Babel/outils/controler.py
Babel/.venv/bin/python Babel/outils/chercher.py "question" [--dans textes]

## Fiches : une par document, sans exception
Nom du fichier : année-auteur-titre-court.md, identique au champ id.

En-tête à remplir :
---
id: 1998-nom-titre-court
kind: reference
origin: imported
type: article
title: "Titre lisible"
authors: ["Nom, Prénom"]
year: 1998
lang: en
themes: [attention]            # réutiliser les mots-clés existants
projects:                      # facultatif : à quoi la fiche sert
  nom-du-projet: "pourquoi"
rights: "tous droits réservés"
files: ["sources/autres/nom original.pdf"]            # l'original, à partir de Babel/
texts: ["textes/autres/nom original.pdf.txt"]         # le texte indexé ; pour un .md ou .txt,
                                                      # l'original lui-même
date_added: "2026-01-15"
---

kind (nature) et dossier dans Babel/wiki/ :
- reference : document de Babel/sources/autres : œuvre publiée d'autrui (fiche dans wiki/sources/)
- source : document de Babel/sources/moi : tout ce qui est à moi, que j'en sois l'auteur ou le détenteur
  (écrits, lettres, entretiens, archives) (fiche dans wiki/sources/)
- concept : idée attachée à un nom ; thesis : affirmation contestable (concepts/)
- entity : personne, collectif, œuvre, lieu, événement (entities/)

origin (provenance) :
- reference : imported (document en main), analysis (web seul), secondary (d'après qui le cite)
- source : self, shared, external
- concept, thesis : self, external, collaborative (née du dialogue)
- entity : pas d'origin

type (forme), listes fermées :
- reference : article, book, chapter, dissertation, catalogue, interview, web_page,
  artwork, image_set, film, audio, other
- source : publication, translation, research_notes, teaching, artwork, artistic_project,
  archive, image_set, transcript, correspondence, other
- entity : person, collective, work, place, event, institution
- concept, thesis : pas de type

Corps :
- document : ## Source (liens), ## Argument, ## Passages (citations exactes, pages),
  ## Portée, ## Liens
- concept, thèse : ## Définition, ## Développement, ## Sources, ## Relations, et
  ## Rapport à mon travail si origin: external
- entité : repères datés, œuvres, documents et images liés
Les liens sont relatifs, et la phrase qui les porte dit la relation. Une de mes
traductions (source, type translation) est reliée à la fiche de l'original.

## Images, sons, films
Chaque image ou série reçoit un fichier compagnon nom.ext.md (auteur, date,
provenance, droits, description ; interprétations à part). Son et film :
transcription avec repères de temps. La fiche cite le compagnon dans texts.

## Droits
Tout ce qui est dans Babel/sources/ est indexé. Noter la situation des droits dans
le champ rights, utile avant de citer ou de reproduire.

## Nouvelles références
Vérifier qu'elle n'est pas déjà là. Chercher une version librement accessible.
Ne contourner aucun péage, protection ou test anti-robot. Demander avant de
télécharger ou de donner mon adresse. Contrôler que le fichier est le bon texte,
complet. Ce qui n'a pas été lu n'est pas présenté comme lu (analysis, secondary).
Introuvable : le noter dans Babel/a_trouver.md et me le rappeler.

## À savoir
- Babel/wiki/index.md est fabriqué par controler.py : ne pas l'écrire à la main.
- Pour un nom ou une expression exacte, chercher aussi les mots dans les fichiers
  de Babel/textes/ et Babel/sources/ : la recherche par le sens peut les manquer.
- Formats non lus par extraire.py (.pages, .doc...) et scans : proposer une
  solution et attendre mon accord.
- Ne pas changer les réglages de l'index sans relancer eprouver.py.
- Le détail est dans Babel/guide_Babel.md, partie 6 : le relire en cas de doute.

## Ingérer un document (toutes les étapes, dans la même séance)
1. extraire.py
2. Lire le document. Écrire la fiche dans Babel/wiki/sources/ avec ses liens ;
3. Créer ou compléter les fiches concept, thèse, entité que cela appelle.
4. Ajouter une entrée à Babel/wiki/log.md.
5. indexer.py
6. controler.py, et corriger ce qu'il signale.

## « babel: mets à jour »
Lancer extraire.py puis controler.py : celui-ci liste les documents sans fiche
(Babel/journal/a_ficher.txt). Les ingérer, puis indexer.

## « babel: … »
Répondre depuis Babel : catalogue et liens, puis recherche dans les fiches, puis
dans les textes ; le web seulement si Babel ne suffit pas. Citer les fiches.

## Séances
« babel: bonjour » : relire ce fichier, le dernier compte rendu de Babel/journal/,
a_trouver.md, et signaler les documents sans fiche.
« babel: ciao » : écrire un compte rendu dans Babel/journal/, indexer, contrôler,
dire ce qui reste en suspens.

## Projets en cours
[Un paragraphe par projet : intention, état.]
```

## 6.3 Traiter le fonds

- **Inventaire d'abord :** formats, volumes, doublons, scans sans texte, fichiers protégés.
- **Formats non couverts** par `extraire.py` (`.pages`, `.doc`, `.pptx`…) : compléter le programme (`textutil` sur Mac, ou autre outil, avec accord).
- **Scans :** proposer une reconnaissance de texte (`ocrmypdf` et ses langues), avec accord.
- **Images :** un fichier compagnon `nom.ext.md` par image ou série (auteur, date, provenance, droits, description ; interprétations à part). Par lots, après avoir dit le coût. Audio et film : transcription ou relevé avec repères de temps.
- **Droits :** tout est indexé. Noter la situation des droits dans le champ `rights` de la fiche.
- **Fiches :** tous les documents du fonds initial, en commençant par `moi` et les textes pivots ; pour un grand fonds, par lots et avec des agents en arrière-plan, la liste de ce qui reste étant donnée par `controler.py`. Tout document a sa fiche, même brève ; une absence ressemble à un oubli.

## 6.4 Le wiki : nature, origine, forme

### `kind` : la nature d'une fiche

| `kind` | Une fiche pour… | Dossier |
|---|---|---|
| `reference` | un document de `sources/autres` : une œuvre publiée d'autrui | `sources/` |
| `source` | un document de `sources/moi` : tout ce qui est à la personne, qu'elle en soit l'auteur ou le détenteur (écrits, lettres, entretiens, archives) | `sources/` |
| `concept` | une idée développée, attachée à un nom réutilisable | `concepts/` |
| `thesis` | une affirmation que l'on pourrait contester | `concepts/` |
| `entity` | une personne, un collectif, une œuvre, un lieu, un événement | `entities/` |

Entre concept et thèse : « l'écologie de l'attention » est un concept ; « l'attention se protège par des milieux plus que par la volonté » est une thèse.

### `origin` : d'où cela vient

La question posée dépend de la nature de la fiche.

| Fiche | Question | Valeurs |
|---|---|---|
| `reference` | Comment la fiche a-t-elle été faite ? | `imported` (document en main), `analysis` (d'après le web seul), `secondary` (d'après un autre auteur qui le cite) |
| `source` | Qui a fait le matériau ? | `self`, `shared` (à plusieurs, dont la personne), `external` |
| `concept`, `thesis` | Qui a eu l'idée ? | `self`, `external`, `collaborative` (née du dialogue) |
| `entity` | (pas d'`origin`) | |

Cette distinction est ce qui évite, deux ans plus tard, de s'attribuer l'idée d'un autre, ou l'inverse.

### `type` : la forme

Les listes sont **fermées**. Sans cela, on voit vite coexister `article`, `journal_article`, `paper` pour la même chose. Pour ajouter une valeur, on l'ajoute d'abord dans `outils/controler.py`.

- `reference` : `article`, `book`, `chapter`, `dissertation`, `catalogue`, `interview`, `web_page`, `artwork`, `image_set`, `film`, `audio`, `other`
- `source` : `publication`, `translation`, `research_notes`, `teaching`, `artwork`, `artistic_project`, `archive`, `image_set`, `transcript`, `correspondence`, `other`
- `entity` : `person`, `collective`, `work`, `place`, `event`, `institution`

## 6.5 Les fiches

### L'en-tête

```yaml
---
id: 1998-nom-titre-court          # identique au nom du fichier, sans .md
kind: reference
origin: imported
type: article
title: "Titre lisible"
authors: ["Nom, Prénom"]
year: 1998
lang: en
themes: [attention, écologie]     # mots-clés libres ; les réutiliser
projects:                          # utile à quoi ? (facultatif)
  essai-attention: "fournit la distinction centrale du chapitre 2"
rights: "tous droits réservés"
files: ["sources/autres/nom original du fichier.pdf"]
texts: ["textes/autres/nom original du fichier.pdf.txt"]
date_added: "2026-01-15"
---
```

Les noms des champs et les valeurs de `kind`, `origin`, `type` restent en anglais, parce que les programmes les lisent. Tout le reste s'écrit dans la langue de la personne.

### Le corps

**Document** (`reference`, `source`) :

```markdown
# Titre
## Source            lien vers l'original et vers le texte
## Argument          ce que dit le document, fidèlement
## Passages          quelques citations exactes, avec la page
## Portée            ce que la personne en fait, ce qu'elle en discute
## Liens             vers concepts, entités, autres documents
```

**Idée** (`concept`, `thesis`) :

```markdown
# Titre
## Définition        ou l'énoncé de la thèse, citable tel quel
## Développement     la structure de l'idée
## Sources           les documents qui la portent
## Relations         prolonge… / s'oppose à… / annonce…
## Rapport à mon travail     (indispensable si origin: external)
```

**Entité** : qui ou quoi, repères datés, œuvres, documents de Babel qui en parlent, images liées.

Une **traduction** de la personne est une `source` de type `translation`, reliée à la `reference` de l'original. Les liens sont relatifs et typés par la phrase qui les porte : `S'oppose à [la thèse de la rareté](../concepts/rarete-attention.md).`

## 6.6 Chercher et faire entrer une nouvelle référence

1. **Vérifier d'abord** que Babel ne l'a pas déjà.
2. **Chercher des versions librement accessibles** : site de l'auteur, archives ouvertes (HAL, arXiv), bibliothèques numériques (Gallica, Internet Archive, Wikisource), revues en accès ouvert, service Unpaywall pour les articles (il demande une adresse électronique : la demander à la personne avant).
3. **Respecter les barrières** : ne pas contourner un péage, une protection ou un test anti-robot. Passer par une bibliothèque, un achat, l'auteur.
4. **Contrôler ce qu'on a obtenu** : le bon texte, complet, la bonne édition. Un fichier mal étiqueté fausse tout ce qui suit.
5. **Ingérer** (toutes les étapes).
6. **Si rien n'est accessible**, noter l'entrée dans `Babel/a_trouver.md` : la référence complète, ce qu'on en attend, où l'on a cherché. Rappeler la liste de temps en temps.

Une fiche faite d'après un résumé ou un commentaire le dit (`analysis` ou `secondary`). On ne fait pas passer pour lu ce qui ne l'a pas été.

**Entretien.** `controler.py` vérifie les en-têtes, les valeurs, les liens cassés, les fichiers introuvables, les fiches isolées, liste les documents sans fiche, et refait le catalogue. Il n'écrase jamais un `index.md` qu'il n'a pas fabriqué. Il ne juge pas le fond : de temps en temps, proposer une relecture des contradictions et des fiches qui reposent sur un résumé seulement.

## 6.7 L'index sémantique

Deux collections : **`wiki`** (les fiches, section par section) et **`textes`** (les documents extraits et les notes). `indexer.py` compare ce qui est sur le disque à ce qui est indexé, ne recalcule que le changé et retire le disparu ; le lancer après chaque ajout. `indexer.py --tout-refaire` reconstruit tout, après un changement de réglage.

| Réglage | Valeur | Raison |
|---|---|---|
| Modèle | `paraphrase-multilingual-MiniLM-L12-v2` | multilingue, léger, sans frais |
| Longueur lue | 256 « tokens » (fragments de mots) | au-delà, le texte est ignoré **sans aucun message** |
| Extrait | 220 tokens, avec 40 de recouvrement | environ un paragraphe |
| En tête d'extrait | le titre du document | un passage pris au milieu d'un livre reste situé |
| Recherche (`ef_search`) | 1000 | la valeur par défaut manque des résultats sur un grand fonds |
| Lecture de la base | par tranches de 5 000 | au-delà d'environ 100 000 extraits, la lecture d'un coup échoue |

Après tout changement : `eprouver.py`, qui vérifie que des passages pris au milieu des documents sont retrouvés.

La recherche par le sens ne remplace pas la recherche de mots : pour un nom ou une expression exacte, chercher aussi dans les fichiers texte.


## 6.8 Les programmes

Essayés sur un petit atelier d'essai (Python 3.12, chromadb 1.5, sentence-transformers 5.6).

### `outils/commun.py` : réglages partagés

```python
"""Réglages et fonctions partagés par les outils de Babel."""
import re
from pathlib import Path
import yaml

BABEL = Path(__file__).resolve().parent.parent
WIKI = BABEL / "wiki"
INDEX = BABEL / "index_semantique"
MODELE = "paraphrase-multilingual-MiniLM-L12-v2"   # multilingue, léger, tourne sur un ordinateur portable
DOSSIERS_WIKI = {"reference": "sources", "source": "sources", "concept": "concepts",
                 "thesis": "concepts", "entity": "entities"}


def lire_fiche(chemin):
    texte = chemin.read_text(encoding="utf-8", errors="replace")
    if texte.startswith("---"):
        fin = texte.find("\n---", 3)
        if fin != -1:
            try:
                return yaml.safe_load(texte[3:fin]) or {}, texte[fin + 4:]
            except yaml.YAMLError as e:
                return {"_erreur": str(e).split("\n")[0]}, texte
    return {"_erreur": "en-tête absent"}, texte


def fiches():
    for dossier in ("sources", "concepts", "entities"):
        for p in sorted((WIKI / dossier).glob("*.md")):
            meta, corps = lire_fiche(p)
            yield p, meta, corps


def nom_de_champ(nom):
    return "projet_" + re.sub(r"\W+", "_", str(nom).lower()).strip("_")


def tout_lire(collection, champs):
    """collection.get() par tranches : d'un seul coup, la base échoue sur une grande collection."""
    tout, debut = {"ids": [], **{k: [] for k in champs}}, 0
    while True:
        page = collection.get(limit=5000, offset=debut, include=champs)
        if not page["ids"]:
            return tout
        tout["ids"] += page["ids"]
        for k in champs:
            tout[k] += list(page[k])
        debut += len(page["ids"])
```

### `outils/extraire.py` : fabrique les versions texte

```python
#!/usr/bin/env python3
"""Fabrique dans textes/ la version texte de chaque document de sources/ (PDF, Word, EPUB, ODT, HTML),
et liste les images qui n'ont pas encore de description. Ne touche jamais aux originaux."""
import subprocess
from commun import BABEL

SOURCES, TEXTES = BABEL / "sources", BABEL / "textes"
PANDOC = {".docx", ".odt", ".epub", ".html", ".htm", ".rtf"}
IMAGES = {".jpg", ".jpeg", ".png", ".tif", ".tiff", ".heic", ".webp"}
faits, vides, sans_description = 0, [], []
for f in sorted(SOURCES.rglob("*")):
    ext = f.suffix.lower()
    cible = (TEXTES / f.relative_to(SOURCES)).with_name(f.name + ".txt")
    if ext in IMAGES:
        if not f.with_name(f.name + ".md").exists():
            sans_description.append(f.relative_to(BABEL))
        continue
    if ext != ".pdf" and ext not in PANDOC:
        continue
    if cible.exists() and cible.stat().st_mtime >= f.stat().st_mtime:
        continue
    cible.parent.mkdir(parents=True, exist_ok=True)
    commande = (["pdftotext", "-layout", str(f), str(cible)] if ext == ".pdf"
                else ["pandoc", str(f), "-t", "plain", "--wrap=none", "-o", str(cible)])
    if subprocess.run(commande).returncode == 0:
        faits += 1
        if len(cible.read_text(errors="replace").split()) < 50:
            vides.append(f.relative_to(BABEL))      # sans doute un PDF scanné : reconnaissance de texte nécessaire
print(f"{faits} texte(s) extrait(s)")
for titre, liste in (("Presque sans texte (scan ?)", vides), ("Images sans description", sans_description)):
    if liste:
        print(f"{titre} :"); [print("  ", x) for x in liste]
```

### `outils/indexer.py` : construit l'index

```python
#!/usr/bin/env python3
"""Construit ou met à jour l'index sémantique : collection `wiki` (les fiches) et `textes` (les documents).
Usage : python3 outils/indexer.py [--tout-refaire]
Les extraits sont découpés en TOKENS, jamais en mots : au-delà de sa limite, le modèle ignore le texte
sans rien signaler. Seul ce qui a changé est recalculé ; ce qui a disparu est retiré."""
import sys
import chromadb
from sentence_transformers import SentenceTransformer
from commun import BABEL, INDEX, MODELE, fiches, nom_de_champ, tout_lire

LU = 256            # tokens lus par le modèle pour chaque extrait
TAILLE = 220        # tokens de texte par extrait (le reste va au titre rappelé en tête)
RECOUVREMENT = 40
LOT = 256

modele = SentenceTransformer(MODELE)
modele.max_seq_length = LU


def decouper(texte):
    texte = texte.strip()
    if len(texte) < 50:
        return []
    pos = modele.tokenizer(texte, add_special_tokens=False, return_offsets_mapping=True,
                           verbose=False)["offset_mapping"]
    morceaux, debut = [], 0
    while True:
        fin = min(debut + TAILLE, len(pos))
        if fin < len(pos):                      # ne pas couper un mot
            fin = next((k for k in range(fin, fin - 25, -1) if texte[pos[k][0] - 1].isspace()), fin)
        morceaux.append(texte[pos[debut][0]:pos[fin - 1][1]].strip())
        if fin >= len(pos):
            return morceaux
        debut = fin - RECOUVREMENT
        for k in range(debut, debut - 10, -1):
            if texte[pos[k][0] - 1].isspace():
                debut = k
                break


def extraits(chemin, titre, texte, meta, cle=""):
    court = " ".join(str(titre).split()[:16])
    for i, m in enumerate(decouper(texte)):
        yield f"{chemin}::{cle}{i}", f"[{court}] {m}", {**meta, "source": chemin, "rang": i}


def extraits_wiki():
    for p, fm, corps in fiches():
        chemin = str(p.relative_to(BABEL))
        meta = {"slug": p.stem, "kind": str(fm.get("kind", "")), "origin": str(fm.get("origin") or ""),
                "type": str(fm.get("type") or "")}
        projets = fm.get("projects") or {}
        meta.update({nom_de_champ(n): True for n, note in projets.items() if note})
        titre = fm.get("title", p.stem)
        sections = ("\n" + corps).split("\n## ")
        sections.append("\n".join(f"{n} : {note}" for n, note in projets.items() if note))
        for k, section in enumerate(sections):
            yield from extraits(chemin, titre, section, meta, cle=f"s{k}-")


def extraits_textes():
    # à quelle fiche appartient chaque texte
    fiche_de = {t: p.stem for p, fm, _ in fiches() for t in (fm.get("texts") or [])}
    for racine in ("textes", "sources", "travaux"):
        for f in sorted((BABEL / racine).rglob("*")):
            chemin = str(f.relative_to(BABEL))
            if f.suffix.lower() not in (".txt", ".md") or (racine == "travaux" and "archive" in chemin.lower().split("/")[:-1]):
                continue
            yield from extraits(chemin, f.stem, f.read_text(encoding="utf-8", errors="replace"),
                                {"zone": racine, "fiche": fiche_de.get(chemin, "")})


def synchroniser(client, nom, voulu, refaire):
    if refaire:
        try:
            client.delete_collection(nom)
        except Exception:
            pass
    c = client.get_or_create_collection(nom, metadata={"hnsw:space": "cosine"}, embedding_function=None)
    c.modify(configuration={"hnsw": {"ef_search": 1000}})     # recherche plus large, donc plus sûre
    d = tout_lire(c, ["documents", "metadatas"])
    ancien = {i: (t, m) for i, t, m in zip(d["ids"], d["documents"], d["metadatas"])}
    vus, lot, ecrits = set(), [], 0

    def vider():
        nonlocal ecrits
        if lot:
            ids, docs, metas = map(list, zip(*lot))
            c.upsert(ids=ids, documents=docs, metadatas=metas,
                     embeddings=modele.encode(docs, batch_size=64, show_progress_bar=False).tolist())
            ecrits += len(lot)
            lot.clear()

    for i, texte, meta in voulu:
        vus.add(i)
        if ancien.get(i) != (texte, meta):
            if i in ancien:                     # métadonnées retirées : repartir de zéro pour cet extrait
                c.delete(ids=[i])
            lot.append((i, texte, meta))
            if len(lot) >= LOT:
                vider()
    vider()
    morts = [i for i in ancien if i not in vus]
    for k in range(0, len(morts), 5000):
        c.delete(ids=morts[k:k + 5000])
    print(f"{nom} : {c.count()} extraits ({ecrits} ajoutés ou modifiés, {len(morts)} retirés)")


if __name__ == "__main__":
    INDEX.mkdir(exist_ok=True)
    client = chromadb.PersistentClient(path=str(INDEX))
    refaire = "--tout-refaire" in sys.argv
    synchroniser(client, "wiki", extraits_wiki(), refaire)
    synchroniser(client, "textes", extraits_textes(), refaire)
```

### `outils/chercher.py` : recherche par le sens

```python
#!/usr/bin/env python3
"""Recherche par le sens.
Usage : python3 outils/chercher.py "question" [--dans wiki|textes] [-n 8] [--kind concept] [--projet nom]"""
import argparse
import chromadb
from sentence_transformers import SentenceTransformer
from commun import INDEX, MODELE, nom_de_champ

a = argparse.ArgumentParser()
a.add_argument("question"); a.add_argument("--dans", default="wiki", choices=["wiki", "textes"])
a.add_argument("-n", type=int, default=8); a.add_argument("--kind"); a.add_argument("--projet")
args = a.parse_args()
conditions = [c for c in ({"kind": args.kind} if args.kind else None,
                          {nom_de_champ(args.projet): True} if args.projet else None) if c]
ou = None if not conditions else conditions[0] if len(conditions) == 1 else {"$and": conditions}
c = chromadb.PersistentClient(path=str(INDEX)).get_collection(args.dans, embedding_function=None)
v = SentenceTransformer(MODELE).encode([args.question]).tolist()
r = c.query(query_embeddings=v, n_results=args.n, where=ou, include=["documents", "metadatas", "distances"])
for texte, m, d in zip(r["documents"][0], r["metadatas"][0], r["distances"][0]):
    print(f"\n— {m['source']}  (proximité {1 - d:.2f})" + (f"  fiche : {m['fiche']}" if m.get("fiche") else ""))
    print(" ".join(texte.split())[:600])
```

### `outils/controler.py` : vérifie le wiki et fait le catalogue

```python
#!/usr/bin/env python3
"""Contrôle la cohérence du wiki et régénère wiki/index.md (le catalogue, jamais écrit à la main).
Usage : python3 outils/controler.py"""
import re
from commun import BABEL, WIKI, DOSSIERS_WIKI, fiches

ORIGINES = {"reference": {"imported", "analysis", "secondary"},
            "source": {"self", "shared", "external"},
            "concept": {"self", "external", "collaborative"},
            "thesis": {"self", "external", "collaborative"}}
TYPES = {
    "reference": {"article", "book", "chapter", "dissertation", "catalogue", "interview", "web_page",
                  "artwork", "image_set", "film", "audio", "other"},
    "source": {"publication", "translation", "research_notes", "teaching", "artwork", "artistic_project",
               "archive", "image_set", "transcript", "correspondence", "other"},
    "entity": {"person", "collective", "work", "place", "event", "institution"},
}
LIEN = re.compile(r"\[[^\]]*\]\(([^)#]+\.md)\)")

toutes = list(fiches())
connus = {p.resolve() for p, _, _ in toutes}
journal = (WIKI / "log.md").read_text(encoding="utf-8") if (WIKI / "log.md").exists() else ""
fautes, cibles, catalogue = [], set(), {}
for p, fm, corps in toutes:
    s = p.stem
    def faute(t): fautes.append(f"[{s}] {t}")
    if "_erreur" in fm:
        faute(fm["_erreur"]); continue
    kind = fm.get("kind")
    if kind not in DOSSIERS_WIKI:
        faute(f"kind inconnu : {kind!r}"); continue
    if p.parent.name != DOSSIERS_WIKI[kind]:
        faute(f"une fiche {kind} va dans wiki/{DOSSIERS_WIKI[kind]}/")
    if fm.get("id") != s:
        faute("id différent du nom de fichier")
    for champ in ("title", "date_added"):
        if not fm.get(champ):
            faute(f"champ manquant : {champ}")
    if kind in ORIGINES and fm.get("origin") not in ORIGINES[kind]:
        faute(f"origin invalide : {fm.get('origin')!r}")
    if kind in TYPES and fm.get("type") not in TYPES[kind]:
        faute(f"type hors liste : {fm.get('type')!r}")
    for chemin in (fm.get("files") or []) + (fm.get("texts") or []):
        if not (BABEL / chemin).exists():
            faute(f"fichier introuvable : {chemin}")
    for cible in LIEN.findall(corps):
        r = (p.parent / cible.replace("%20", " ")).resolve()
        if r.is_relative_to(WIKI.resolve()):
            if r in connus:
                if r != p.resolve():
                    cibles.add(r)
            else:
                faute(f"lien cassé : {cible}")
    if s not in journal:
        faute("aucune entrée dans wiki/log.md")
    catalogue.setdefault(kind, []).append((str(fm.get("title", s)), p, fm))

lignes = ["# Catalogue du wiki", "", "Fichier fabriqué par outils/controler.py. Ne pas le modifier à la main.", ""]
for kind in DOSSIERS_WIKI:
    if kind in catalogue:
        lignes += [f"## {kind} ({len(catalogue[kind])})", ""]
        for titre, p, fm in sorted(catalogue[kind], key=lambda x: x[0].lower()):
            infos = " · ".join(str(x) for x in (fm.get("type"), fm.get("origin"), ", ".join(fm.get("themes") or [])) if x)
            lignes.append(f"- [{titre}]({p.relative_to(WIKI)}) — {infos}")
        lignes.append("")
catalogue_md = WIKI / "index.md"
if catalogue_md.exists() and "Fichier fabriqué par outils/controler.py" not in catalogue_md.read_text(encoding="utf-8", errors="replace"):
    print("ATTENTION : wiki/index.md n'a pas été fabriqué par ce programme. Il n'est pas écrasé ; le déplacer d'abord.")
else:
    catalogue_md.write_text("\n".join(lignes), encoding="utf-8")
seules = [p.stem for p, fm, _ in toutes if p.resolve() not in cibles]
print(f"{len(toutes)} fiches ; {len(fautes)} faute(s) ; {len(seules)} fiche(s) qu'aucune autre ne cite")
for f in fautes:
    print("  ", f)
if seules:
    print("À relier :", ", ".join(seules[:30]))

# documents de sources/ qu'aucune fiche ne décrit encore
decrits = {str(c) for _, fm, _ in toutes for champ in ("files", "texts") for c in (fm.get(champ) or [])}
a_ficher = []
for f in sorted((BABEL / "sources").rglob("*")):
    if not f.is_file() or f.name.startswith("."):
        continue
    if f.suffix.lower() == ".md" and f.with_suffix("").is_file():
        continue                                   # description d'une image : elle accompagne l'image
    chemin = str(f.relative_to(BABEL))
    if chemin not in decrits:
        a_ficher.append(chemin)
(BABEL / "journal").mkdir(exist_ok=True)
(BABEL / "journal" / "a_ficher.txt").write_text("\n".join(a_ficher), encoding="utf-8")
print(f"{len(a_ficher)} document(s) sans fiche (liste : journal/a_ficher.txt)")
```

### `outils/eprouver.py` : éprouve la recherche

```python
#!/usr/bin/env python3
"""Éprouve la recherche : tire des passages au milieu des documents et vérifie que l'index les retrouve.
Usage : python3 outils/eprouver.py [-n 100]   (à lancer après tout changement de réglage)"""
import random, sys
import chromadb
from sentence_transformers import SentenceTransformer
from commun import INDEX, MODELE, tout_lire

n = int(sys.argv[sys.argv.index("-n") + 1]) if "-n" in sys.argv else 100
c = chromadb.PersistentClient(path=str(INDEX)).get_collection("textes", embedding_function=None)
d = tout_lire(c, ["documents", "metadatas"])
rng = random.Random(1)
cas = [(t.split(), m["source"]) for t, m in zip(d["documents"], d["metadatas"]) if len(t.split()) >= 60]
rng.shuffle(cas)
cas = cas[:n]
if not cas:
    sys.exit("Pas encore assez de texte pour un essai.")
modele = SentenceTransformer(MODELE)
modele.max_seq_length = 256
passage = document = 0
for mots, source in cas:
    i = rng.randrange(10, len(mots) - 30)
    question = " ".join(mots[i:i + 25])
    r = c.query(query_embeddings=modele.encode([question]).tolist(), n_results=10, include=["documents", "metadatas"])
    cle = " ".join(mots[i + 8:i + 16])
    passage += any(cle in " ".join(t.split()) for t in r["documents"][0])
    document += any(m["source"] == source for m in r["metadatas"][0])
print(f"{len(cas)} essais : passage retrouvé {100 * passage / len(cas):.0f} %, bon document {100 * document / len(cas):.0f} %")
```
