

# 🚀 Rétrospective Agile : les 12 axes d'une Sprint Retrospective

> **De l'amélioration continue à l'excellence collective et individuelle.**
> Un portail interactif, en français, pour préparer, animer et suivre une Sprint Retrospective Scrum qui fait vraiment progresser l'équipe.

🔗 **Accès en ligne : [sanogotech.github.io/retrospectiveAgile](https://sanogotech.github.io/retrospectiveAgile/)**

**SCRUM = INSPECTER + APPRENDRE + ADAPTER + PROGRESSER**

---

## 📑 Sommaire

1. [Présentation](#-présentation)
2. [Fonctionnalités du portail](#-fonctionnalités-du-portail)
3. [Démarrage rapide](#-démarrage-rapide)
4. [Publier sur GitHub Pages](#-publier-sur-github-pages)
5. [Rappels du Scrum Guide 2020](#-rappels-du-scrum-guide-2020)
6. [Guide pas à pas de la rétrospective](#-guide-pas-à-pas-de-la-rétrospective)
7. [Les 12 tableaux de synthèse des axes](#-les-12-tableaux-de-synthèse-des-axes)
8. [Les 7 leviers de la transformation](#-les-7-leviers-de-la-transformation)
9. [Votes et outils de décision](#-votes-et-outils-de-décision)
10. [Check-list du Scrum Master facilitateur](#-check-list-du-scrum-master-facilitateur)
11. [Sagesse de la rétrospective](#-sagesse-de-la-rétrospective)
12. [Tips du facilitateur](#-tips-du-facilitateur)
13. [Structure du dépôt](#-structure-du-dépôt)
14. [Auteur et licence](#-auteur-et-licence)

---

## 🎯 Présentation

La Sprint Retrospective est l'événement où la Scrum Team inspecte sa façon de travailler et décide comment s'améliorer. Ce portail outille le Scrum Master et l'équipe autour de **12 axes de réflexion** et **7 leviers de transformation**, avec des outils ludiques prêts à projeter.

**Public visé** : Scrum Masters, Product Owners, Developers, coachs agiles, formateurs et candidats à la certification **PSM I** (Scrum.org).

**Objectif** : analyser, apprendre, corriger, innover et progresser pour faire mieux à chaque Sprint.

> Une rétrospective réussie ne cherche pas de coupables : elle construit une meilleure équipe et de meilleures façons de travailler. 💪

---

## ✨ Fonctionnalités du portail

| Onglet | Contenu |
|---|---|
| 🎡 **Roue des 12 axes** | Roue cliquable ou à faire tourner ; pour chaque axe : questions, lien Scrum, ateliers, conseil, bonne et mauvaise pratique, REX |
| 🧭 **Guide pas à pas** | 7 étapes, de la préparation au suivi, avec calcul de la timebox selon la durée du Sprint |
| 📚 **10 exemples** | 10 rétrospectives complètes à sélectionner : contexte, format, déroulé minuté, 10 questions, observations, actions SMART, indicateur, piège ; mode projection plein écran |
| 🤖 **Prompts IA** | 10 prompts prêts à copier pour générer 10 questions, et un générateur de prompt sur mesure |
| 🔢 **12 axes** | Fiches filtrables par famille : Analyser, Leviers, Équipe et action, Dimension humaine |
| ⚙️ **7 leviers** | Continuer, Arrêter, Diminuer, Augmenter, Innover, Renoncer, Agir ; philosophie de la performance |
| 🎲 **Outils ludiques** | Tirage d'axes, météo d'équipe, minuteur, ROTI, tableau des 7 leviers avec vote par points, plan d'action SMART |
| ✋ **Votes et concepts** | Vote de 1 à 5 doigts, échelle de 9 couleurs, carte de chaleur des axes, Safety Check, 5 pourquoi, matrice impact / effort, cercles de contrôle, mur des Kudos |
| ✅ **Check-list** | Avant, pendant, après la séance, avec barre de progression |
| ⚖️ **Bonne vs mauvaise** | Jeu éclair avec score et comparatif axe par axe |
| 📖 **REX** | 6 retours d'expérience : contexte, symptôme, action, résultat, leçon |
| 🎓 **Quiz PSM I** | 10 questions sur la rétrospective, avec explications |
| ❓ **Aide contextuelle** | Bouton permanent, contenu adapté à l'onglet ouvert |

**Caractéristiques techniques**

- Un seul fichier `index.html`, sans installation ni serveur.
- Fonctionne sur ordinateur, tablette et téléphone, en thème clair ou sombre.
- Les votes, notes et actions sont conservés **uniquement dans le navigateur** de l'utilisateur. Copiez le tableau et le plan d'action à la fin de chaque séance.
- La police Overpass se charge depuis Google Fonts ; hors connexion, une police système prend le relais.

---

## ⚡ Démarrage rapide

1. Ouvrez le lien en ligne, ou double-cliquez sur `index.html` après téléchargement.
2. Dans **Guide pas à pas**, choisissez la durée du Sprint pour obtenir la timebox.
3. Dans **10 exemples**, sélectionnez la situation la plus proche de votre Sprint.
4. Pendant la séance, utilisez **Mode projection**, la météo, le tableau des leviers et le vote de confiance.
5. En clôture, remplissez le **plan d'action SMART**, faites le ROTI, puis copiez les résultats.

---

## 🌐 Publier sur GitHub Pages

1. Créez le dépôt **public** `retrospectiveAgile`.
2. Déposez le fichier sous le nom **`index.html`**, avec ce `README.md`.
3. Ouvrez **Settings → Pages**.
4. Choisissez **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
5. Après une à deux minutes, le portail est accessible à l'adresse `https://sanogotech.github.io/retrospectiveAgile/`.

> Partagez le lien en copier-coller : respectez exactement la casse du nom du dépôt.

---

## 📘 Rappels du Scrum Guide 2020

| Élément | Ce que dit le Scrum Guide |
|---|---|
| **Objectif** | Planifier des moyens d'augmenter la qualité et l'efficacité |
| **Moment** | Conclut le Sprint, après la Sprint Review |
| **Participants** | La Scrum Team : Product Owner, Scrum Master, Developers |
| **Timebox** | 3 heures maximum pour un Sprint d'un mois, généralement moins pour un Sprint plus court |
| **Objet de l'inspection** | Les individus, les interactions, les processus, les outils et la Definition of Done |
| **Contenu** | Ce qui s'est bien passé, les problèmes rencontrés, comment ils ont été résolus ou non |
| **Résultat** | Les changements les plus utiles ; les améliorations les plus impactantes sont traitées dès que possible et peuvent être ajoutées au Sprint Backlog du Sprint suivant |
| **Rôle du Scrum Master** | S'assure que l'événement a lieu, qu'il est positif, productif et tenu dans la timebox ; il facilite, l'équipe décide |

> ℹ️ Les axes 1 à 10 se rattachent directement à l'inspection prévue par le Scrum Guide. Les axes **11 (Spiritualité et développement personnel)** et **12 (Audace et détermination)** sont un **enrichissement** : ils s'abordent sur une base volontaire, dans le respect des convictions de chacun.

Timebox indicative, proportionnelle à la règle des 3 heures par mois :

| Durée du Sprint | Timebox maximale indicative |
|---|---|
| 1 semaine | 45 min |
| 2 semaines | 1 h 30 |
| 3 semaines | 2 h 15 |
| 4 semaines (1 mois) | 3 h |

---

## 🧭 Guide pas à pas de la rétrospective

| # | Étape | Part de la timebox | Activités clés | Axes |
|---|---|---|---|---|
| Av | **Préparer** | Hors séance | Relire les actions précédentes, rassembler les faits du Sprint, choisir 2 à 4 axes et un format | — |
| 1 | **Ouvrir et créer la sécurité** | 10 % | Météo, rappel de la Directive première, objectif, revue des actions précédentes | 9 |
| 2 | **Collecter les faits** | 25 % | Timeline du Sprint, ce qui a marché ou non, obstacles et risques | 1, 2, 3 |
| 3 | **Comprendre et explorer** | 25 % | Regroupement, 5 pourquoi, classement dans les 7 leviers, question ultime | 4 à 8, 11, 12 |
| 4 | **Décider des actions** | 25 % | Vote par points, vote de confiance, 1 à 3 actions SMART | 10 |
| 5 | **Clôturer** | 10 % | Résumé, ROTI, Kudos, rétro de la rétro | 9 |
| Ap | **Suivre** | Hors séance | Actions visibles dans le Sprint Backlog, obstacles portés par le Scrum Master, effet mesuré à la rétro suivante | 10 |

5 % de la timebox restent en marge de sécurité.

---

## 📊 Les 12 tableaux de synthèse des axes

> Ne traitez pas les 12 axes à chaque séance : choisissez-en 2 à 4 et faites tourner les autres d'un Sprint à l'autre.

### Tableau 1 — 🔍 Bilan & apprentissages

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Qu'est-ce qui a bien ou mal fonctionné ? Quelles leçons avons-nous apprises ? |
| **Lien Scrum** | Pilier Inspection : partir des faits du Sprint (Sprint Goal, éléments Done, incidents) |
| **Ateliers** | Timeline du Sprint, Mad / Sad / Glad, 4L (Liked, Learned, Lacked, Longed for) |
| **Conseil** | Des faits datés avant les opinions : « Quand ? Combien de fois ? Qu'avons-nous observé ? » |
| ✅ **Bonne pratique** | S'appuyer sur le Sprint Goal, les éléments Done et les retours de la Sprint Review |
| ❌ **Mauvaise pratique** | Conclure en deux minutes que « tout va bien » sans aucune donnée |
| **Levier principal** | Continuer |
| **REX** | Une timeline au mur révèle deux jours perdus à attendre un environnement de test |

### Tableau 2 — 🚧 Blocages & obstacles

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Qu'est-ce qui nous ralentit ? Quels obstacles devons-nous éliminer ? |
| **Lien Scrum** | Le Scrum Master provoque la suppression des obstacles au progrès de l'équipe |
| **Ateliers** | Speed Boat / Sailboat (les ancres), cercles de contrôle |
| **Conseil** | Classer : contrôler, influencer, subir ; agir d'abord sur le premier cercle |
| ✅ **Bonne pratique** | Chaque obstacle retenu a un propriétaire et une prochaine étape |
| ❌ **Mauvaise pratique** | Une liste de plaintes identique trois Sprints plus tard |
| **Levier principal** | Arrêter, Agir |
| **REX** | Un obstacle d'accès en production, présent depuis 4 Sprints, est résolu en une semaine après escalade chiffrée |

### Tableau 3 — ⚠️ Risques & anticipation

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quels risques peuvent compromettre nos objectifs ? Comment mieux les prévenir ? |
| **Lien Scrum** | Transparence : rendre les risques visibles tôt pour adapter à temps |
| **Ateliers** | Pre-mortem, Sailboat (les rochers) |
| **Conseil** | Retenir 3 risques au plus fort couple probabilité × impact, chacun avec une mesure préventive |
| ✅ **Bonne pratique** | Un pre-mortem court qui débouche sur une mesure concrète |
| ❌ **Mauvaise pratique** | Une heure de débat théorique sur des risques improbables |
| **Levier principal** | Agir |
| **REX** | Dépendance à un seul développeur sur le module paiement : binômage planifié dès le Sprint suivant |

### Tableau 4 — ➖ Diminuer & réduire

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quelles activités, réunions et interruptions réduire ? Quels gaspillages éliminer ? |
| **Lien Scrum** | Lean : travail partiellement fait, attentes, changements de contexte, transferts, défauts |
| **Ateliers** | Starfish (« moins de »), cartographie des interruptions |
| **Conseil** | Mesurer avant de couper : compter interruptions et réunions sur une semaine type |
| ✅ **Bonne pratique** | Réduire le travail en cours pour finir avant de commencer |
| ❌ **Mauvaise pratique** | Supprimer le Daily Scrum « pour gagner du temps » |
| **Levier principal** | Diminuer |
| **REX** | 23 sollicitations hors Sprint en une semaine : un canal unique filtré par le Product Owner stabilise le flux |

### Tableau 5 — ➕ Augmenter & renforcer

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quelles compétences et bonnes pratiques développer ? Quels efforts et résultats renforcer ? |
| **Lien Scrum** | Amélioration continue : capitaliser sur ce qui marche autant que corriger |
| **Ateliers** | Starfish (« plus de »), Kudos, matrice de compétences |
| **Conseil** | Nommer précisément la pratique qui a marché pour qu'elle soit reproductible |
| ✅ **Bonne pratique** | Renforcer une pratique précise, par exemple les revues de code en binôme |
| ❌ **Mauvaise pratique** | Des félicitations vagues que personne ne sait reproduire |
| **Levier principal** | Augmenter |
| **REX** | Un seul testeur automaticien : deux sessions de partage planifiées par Sprint |

### Tableau 6 — 🛑 Arrêter & abandonner

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quelles mauvaises habitudes supprimer ? Quelles pratiques inefficaces abandonner ? |
| **Lien Scrum** | Adaptation : arrêter ce qui ne produit pas de valeur libère de la capacité |
| **Ateliers** | Start / Stop / Continue, liste « à ne plus faire » |
| **Conseil** | Une seule chose arrêtée et tenue vaut mieux que cinq promesses |
| ✅ **Bonne pratique** | Arrêter les rapports que personne ne lit, après vérification |
| ❌ **Mauvaise pratique** | Abandonner les tests pour « livrer plus vite » |
| **Levier principal** | Arrêter |
| **REX** | Fin du reporting hebdomadaire manuel : les parties prenantes suivent le Product Backlog et l'incrément en Sprint Review |

### Tableau 7 — 💡 Innovation & expérimentation

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quelles nouvelles idées, méthodes et technologies tester ? Comment penser autrement ? |
| **Lien Scrum** | Empirisme : hypothèse, expérience sur un Sprint, mesure, décision |
| **Ateliers** | Lean Coffee, carte d'expérience « Nous croyons que… Nous le saurons quand… » |
| **Conseil** | Toute idée nouvelle devient une expérience timeboxée avec un critère de succès |
| ✅ **Bonne pratique** | Tester le mob programming sur une User Story, puis en tirer le bilan |
| ❌ **Mauvaise pratique** | Changer d'outil chaque Sprint sans jamais mesurer l'effet |
| **Levier principal** | Innover |
| **REX** | La démo directe aux utilisateurs terrain, testée un Sprint, devient la norme |

### Tableau 8 — 🎯 Sacrifices & renoncements

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | À quoi renoncer pour atteindre l'essentiel ? Quelles fausses priorités abandonner ? |
| **Lien Scrum** | Valeur Focus : tout ce qui ne sert pas le Sprint Goal se discute |
| **Ateliers** | Matrice urgence / importance, liste des renoncements |
| **Conseil** | Pour chaque nouvel engagement : « À quoi renonçons-nous en échange ? » |
| ✅ **Bonne pratique** | Renoncer à un « nice to have » pour sécuriser le Sprint Goal |
| ❌ **Mauvaise pratique** | Tout garder et ajouter, jusqu'à la surcharge |
| **Levier principal** | Renoncer |
| **REX** | 3 éléments secondaires retirés : Sprint Goal atteint pour la première fois depuis 2 mois |

### Tableau 9 — 🤝 Collaboration & communication

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Comment mieux travailler ensemble ? Comment renforcer l'entraide, la confiance et l'autonomie ? |
| **Lien Scrum** | Valeurs Ouverture et Respect ; équipe autogérée et pluridisciplinaire |
| **Ateliers** | Team Radar, Kudos, Safety Check, Directive première en ouverture |
| **Conseil** | Partir du principe que chacun a fait de son mieux avec ce qu'il savait et le contexte du moment |
| ✅ **Bonne pratique** | Parler des interactions et des processus, pas des personnes |
| ❌ **Mauvaise pratique** | Pointer du doigt un membre de l'équipe devant tous |
| **Levier principal** | Augmenter, Continuer |
| **REX** | Les tensions Dev / PO baissent avec un affinage hebdomadaire commun du Product Backlog |

### Tableau 10 — 🚀 Actions & engagements

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Quelles actions concrètes entreprendre ? Qui fait quoi et pour quand ? |
| **Lien Scrum** | Les améliorations les plus impactantes peuvent être ajoutées au Sprint Backlog du Sprint suivant |
| **Ateliers** | Vote par points, vote de 1 à 5 doigts, matrice impact / effort, plan SMART |
| **Conseil** | 3 actions au plus, chacune avec responsable, échéance et critère de réussite |
| ✅ **Bonne pratique** | 1 à 3 actions SMART, visibles dans le Sprint Backlog |
| ❌ **Mauvaise pratique** | 15 actions sans responsable, oubliées le lendemain |
| **Levier principal** | Agir |
| **REX** | De 12 actions par rétro, presque jamais faites, à 2 actions au Sprint Backlog : elles sont réalisées |

### Tableau 11 — 🙏 Spiritualité & développement personnel

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Comment renforcer nos valeurs, notre foi et notre discipline intérieure ? Comment développer connaissance de soi, maîtrise émotionnelle et sagesse ? Que devons-nous apprendre pour devenir de meilleures personnes et de meilleurs professionnels ? |
| **Lien Scrum** | Enrichissement hors Scrum Guide ; lien avec les 5 valeurs Scrum et le respect de chacun |
| **Ateliers** | Temps de réflexion individuel silencieux, revue des 5 valeurs, engagement personnel facultatif |
| **Conseil** | Inviter, ne jamais imposer ; chacun partage ce qu'il souhaite, selon ses convictions |
| ✅ **Bonne pratique** | Un temps libre de réflexion sur les valeurs et la maîtrise de soi, partagé volontairement |
| ❌ **Mauvaise pratique** | Imposer une croyance ou juger la foi ou la vie privée d'un collègue |
| **Levier principal** | Augmenter |
| **REX** | Trois minutes de silence avant le partage : les plus réservés prennent davantage la parole |

### Tableau 12 — 🔥 Audace, niaque & détermination

| Rubrique | Synthèse |
|---|---|
| **Questions clés** | Osons-nous sortir de notre zone de confort ? Avons-nous assez de courage face aux difficultés ? Comment renforcer persévérance, résilience, ambition et esprit de conquête ? |
| **Lien Scrum** | Valeur Courage ; rythme soutenable (Manifeste agile) |
| **Ateliers** | Zones confort / apprentissage / panique, défi d'équipe du Sprint |
| **Conseil** | Un défi ambitieux mais soutenable ; l'audace ne veut pas dire heures supplémentaires |
| ✅ **Bonne pratique** | Oser dire non à un engagement irréaliste et le justifier |
| ❌ **Mauvaise pratique** | Glorifier l'héroïsme et les nuits blanches |
| **Levier principal** | Innover, Agir |
| **REX** | Présenter tôt un incrément imparfait au client évite un mois de développement inutile |

---

## ⚙️ Les 7 leviers de la transformation

| Levier | Philosophie | Question à poser |
|---|---|---|
| **Continuer** | Préserver les bonnes pratiques | Que faisons-nous bien et devons garder ? |
| **Arrêter** | Éliminer les mauvaises pratiques | Que devons-nous cesser dès maintenant ? |
| **Diminuer** | Réduire les gaspillages | Que devons-nous faire moins ? |
| **Augmenter** | Renforcer les points forts | Que devons-nous faire davantage ? |
| **Innover** | Oser de nouvelles approches | Quelle expérience tenter ce Sprint ? |
| **Renoncer** | Se concentrer sur l'essentiel | À quoi renonçons-nous pour l'essentiel ? |
| **Agir** | Transformer les idées en résultats | Qui fait quoi, pour quand ? |

---

## ✋ Votes et outils de décision

### Vote de confiance : de 1 à 5 doigts (Fist of Five)

| Doigts | Signification | Conduite à tenir |
|---|---|---|
| ☝️ 1 | Opposition : je bloque | La personne s'exprime, on ajuste, on revote |
| ✌️ 2 | Fortes réserves | La personne s'exprime, on ajuste, on revote |
| 🤟 3 | Neutre : je suivrai, avec réserves | Adoption possible, réserves notées |
| 🖖 4 | Accord : je soutiens | Adoption |
| 🖐️ 5 | Adhésion totale : je m'engage et je porte | Adoption |

**Règle** : tout le monde vote en même temps. Une seule main à 1 ou 2 doigts suffit pour rouvrir la discussion.

### Échelle de couleurs : 9 niveaux

| Couleur | Signification | Levier conseillé |
|---|---|---|
| 🟥 Rouge vif | Critique, bloquant | Arrêter, agir tout de suite, escalader |
| 🩷 Rouge clair | Grave | Traiter dès ce Sprint |
| 🟧 Orange vif | Préoccupant, se dégrade | Diminuer, plan d'action |
| 🟠 Orange clair | Vigilance, signaux d'alerte | Surveiller, anticiper |
| 🟨 Jaune vif | Fragile, instable | Renforcer |
| 🟡 Jaune clair | Acceptable, améliorable | Augmenter |
| 🟢 Vert clair | Bon, fonctionne bien | Continuer |
| 🟩 Vert vif | Très bon, maîtrisé | Préserver, partager |
| 🟦 Bleu | Excellence, exemplaire | Partager, innover |

Appliquée aux 12 axes, cette échelle donne une **carte de chaleur** : les axes en rouge et en orange deviennent la priorité de la séance.

### Cinq concepts complémentaires

| Concept | Quand l'utiliser | Ce qu'il apporte |
|---|---|---|
| **Safety Check** | En ouverture | Mesure anonyme de la sécurité psychologique ; sous 3 de moyenne, passer à un format anonyme |
| **5 pourquoi** | Phase Comprendre | Remonter d'un fait observé à la cause racine, sans viser de personne |
| **Matrice impact / effort** | Phase Décider | Gains rapides d'abord, projets majeurs à découper, renoncer au reste |
| **Cercles de contrôle** | Phases Collecter et Décider | Agir sur ce que l'équipe contrôle ; le Scrum Master porte ce qu'elle influence |
| **Mur des Kudos** | En clôture | Reconnaissance de faits précis ; renforce engagement et respect |

---

## ✅ Check-list du Scrum Master facilitateur

### Avant la séance

- [ ] Date et timebox fixées, Scrum Team complète invitée
- [ ] Actions du Sprint précédent relues et leur état connu
- [ ] Faits du Sprint rassemblés : Sprint Goal, éléments Done, incidents, retours de la Sprint Review
- [ ] 2 à 4 axes et un format choisis
- [ ] Matériel prêt : tableau, post-its, minuteur, portail ouvert
- [ ] Personnes à distance équipées pour contribuer

### Pendant la séance

- [ ] Directive première rappelée
- [ ] Safety Check ou météo réalisé
- [ ] Chacun a pu s'exprimer, y compris les plus discrets
- [ ] Faits séparés des opinions
- [ ] Discussion centrée sur les processus, pas sur les personnes
- [ ] Idées classées dans les 7 leviers
- [ ] 1 à 3 actions SMART décidées et validées par un vote de confiance
- [ ] Chaque action a un responsable, une échéance et un critère de réussite
- [ ] Timebox respectée

### Après la séance

- [ ] Actions ajoutées au Sprint Backlog suivant
- [ ] Tableau et plan d'action copiés et partagés avec l'équipe
- [ ] Obstacles hors de portée de l'équipe portés par le Scrum Master
- [ ] Format ajusté selon le ROTI
- [ ] Effet des actions vérifié à la rétrospective suivante

---

## 💎 Sagesse de la rétrospective

> **« Pour obtenir le maximum, il faut savoir renoncer au minimum. »**

| Moins de… | Plus de… |
|---|---|
| Dispersion | Concentration |
| Peur | Audace |
| Excuses | Responsabilité |
| Paroles | Actions |
| Ego | Collaboration |
| Procrastination | Discipline |
| Résignation | Niaque |
| — | Foi, connaissance et détermination |

**Maximes à afficher dans la salle**

- 🪞 On corrige le système, pas les personnes.
- 🧱 Une action tenue vaut mieux que dix promesses.
- 🔦 Ce qui n'est pas rendu visible ne peut pas être amélioré.
- 🌱 Un échec analysé devient un apprentissage ; un échec caché se répète.
- 🎯 Dire non à l'accessoire, c'est dire oui à l'essentiel.
- 🤝 La confiance précède la transparence, la transparence précède l'amélioration.
- 🔁 Petits pas, chaque Sprint : l'excellence est une habitude, pas un exploit.
- 🔥 Le courage n'est pas l'absence de peur, c'est agir malgré elle, à un rythme soutenable.

### 🔥 La question ultime

> **« Que devons-nous changer individuellement et collectivement pour devenir une équipe plus performante, plus audacieuse, plus disciplinée et capable de créer davantage de valeur au prochain Sprint ? »**

---

## 💡 Tips du facilitateur

| # | Tip | Pourquoi |
|---|---|---|
| 1 | **Changez de format régulièrement** (roue des axes, tirage au sort) | La routine tue la participation |
| 2 | **Commencez par revoir les actions précédentes** | Sans suivi, les engagements perdent leur sens |
| 3 | **Faites écrire avant de faire parler** (2 à 3 minutes en silence) | Les plus discrets contribuent autant que les plus bavards |
| 4 | **Exigez des faits datés** | Les impressions divisent, les faits rassemblent |
| 5 | **Utilisez la Directive première après un incident** | Elle protège la sécurité psychologique |
| 6 | **Limitez-vous à 3 actions** | Moins d'actions, plus de réalisations |
| 7 | **Votez tous en même temps** (doigts, couleurs, points) | On évite l'effet de suivisme |
| 8 | **Inscrivez les actions au Sprint Backlog** | Ce qui n'est pas planifié n'est pas fait |
| 9 | **Gardez la rétro dans la Scrum Team** | Une présence extérieure non souhaitée réduit la transparence |
| 10 | **Ne sautez jamais la rétro**, même après un excellent Sprint | Il y a toujours quelque chose à apprendre |
| 11 | **Respectez la timebox** | Une rétro trop longue épuise et dilue les décisions |
| 12 | **Faites la rétro de la rétro** (ROTI) | Le format lui-même doit s'améliorer |
| 13 | **Abordez les axes 11 et 12 sur une base volontaire** | Respect des convictions et de l'intimité de chacun |
| 14 | **Relisez les questions générées par l'IA** | Vérifiez qu'elles sont sans blâme et conformes au Scrum Guide |

---

## 📁 Structure du dépôt

```
retrospectiveAgile/
├── index.html   # Le portail complet (HTML, CSS et JavaScript dans un seul fichier)
└── README.md    # Ce document
```

---

## 👤 Auteur et licence

**SANOGO Souleymane** — Consultant formateur et expert SI (architecture d'entreprise, Agile, DevSecOps), certifié PSM I et PSPO I, Abidjan, Côte d'Ivoire.

Portail conçu pour la formation **Scrum PSM I : de zéro à héros**. Il complète le portail de révision [quizPSM1SCRUMInAction](https://sanogotech.github.io/quizPSM1SCRUMInAction/indexQuiz.html).

**Référence** : Scrum Guide 2020, Ken Schwaber et Jeff Sutherland, [scrumguides.org](https://scrumguides.org/scrum-guide.html). Les exemples, REX et chiffres du portail sont illustratifs et composés pour la formation.

Usage libre à des fins de formation et d'animation d'équipes. Merci de citer la source en cas de réutilisation.

---

<p align="center"><b>INSPECTER · APPRENDRE · ADAPTER · PROGRESSER</b><br>Une rétrospective réussie construit une meilleure équipe. 💪</p>

