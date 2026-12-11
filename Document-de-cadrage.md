# Document de cadrage

## 1. Problème abordé et besoin

Chaque année, le ministère de l'Intérieur publie le nombre d'actes antimusulmans recensés en France (326 en 2025, soit +88 % par rapport à 2024). Ces chiffres, basés sur les plaintes et signalements enregistrés par la police et la gendarmerie, orientent le débat public. Pourtant, de l'aveu même du ministère, ils restent bien en dessous de la réalité : beaucoup de victimes renoncent à signaler les faits, par peur des représailles, par lassitude ou parce qu'elles finissent par les banaliser. Les enquêtes de victimation le confirment : seule une victime d'injures racistes sur vingt porte plainte, et en France, 82 % des personnes d'origine nord-africaine victimes de harcèlement raciste n'en parlent à aucune organisation (FRA, 2022). Le grand public ne voit donc que la partie émergée de l'iceberg. Notre projet répond à ce besoin : rendre visible et compréhensible l'écart entre ce qui est réellement vécu et ce qui est officiellement compté, en montrant son ampleur, son évolution et ses causes.

## 2. Public cible et tâches

**Public principal**: Nous nous adressons au grand public, des lecteurs sans connaissance en statistique, qui connaissent surtout les chiffres officiels des médias. Notre objectif est de mettre en place un article interactif, lisible en quelques minutes, qui explique directement au fil de la lecture d'où provient chaque donnée.

**Tâches que le projet permettra d'effectuer** :

1. **Estimer l'ampleur de l'écart**: « pour un acte antimusulman recensé officiellement, combien de faits sont réellement subis ? » L'utilisateur fait varier l'hypothèse de taux de signalement et voit la partie immergée de l'iceberg grandir ou diminuer.
2. **Suivre l'évolution des actes recensés de 2010 à 2025** et repérer les pics (2015, 2025) en lien avec l'actualité, grâce à une frise annotée.
3. **Identifier les principales raisons du non-signalement** (« cela n'aurait rien changé », méconnaissance des démarches, peur, banalisation…) et comparer leur poids.

Pourquoi ces tâches : elles répondent aux trois réflexes de tout lecteur face à un chiffre officiel : quelle est la réalité derrière le bilan ? (l'ampleur), le phénomène prend-il de l'ampleur ? (l'évolution), et pourquoi l'essentiel reste-t-il invisible ? (les causes). Ensemble, ces trois axes permettent de dépasser le chiffre brut pour comprendre comment il est fabriqué — ce qui constitue le cœur de notre problématique.

## 3. Sources de données
**Ministère de l'Intérieur – Bilans des actes antireligieux (série 2010-2025)**:
* **Intérêt principal**: La « partie émergée », chiffres officiels utilisés dans le débat public, longue série temporelle.
* **Limites**: Repose sur les plaintes et signalements, donc sous-estimée ; le ministère précise qu'il ne s'agit pas d'une statistique institutionnelle ; données publiées en PDF (extraction manuelle) ; possibles changements de méthode dans le temps.

**Enquêtes de victimation (CVS puis VRS, SSMSI) via les rapports de la CNCDH**:
* **Intérêt principal**: La « partie immergée » : mesure des faits subis, indépendamment de la plainte.
* **Limites**: Porte sur le racisme en général, pas spécifiquement sur l'islamophobie ; agrégats publiés dans des rapports, peu de données brutes

**FRA – Enquête EU-MIDIS III (2021-2022, 16 124 répondants, data explorer)**:
* **Intérêt principal**: Données déjà exportables (XLSX) ; seule source détaillée sur les raisons du non-signalement ; comparaison européenne possible
* **Limites**: Échantillon défini par l'origine (Afrique du Nord en France), pas par la religion ; une seule vague ; marges d'erreur non affichées dans l'outil

### Fusion des sources:
Pour estimer la partie immergée de l'iceberg, nous combinons les actes recensés par le ministère avec les taux de signalement issus des enquêtes de victimation (VRS, FRA). Comme ces sources ne couvrent pas exactement le même périmètre (« actes antimusulmans » d'un côté, « atteintes racistes » de l'autre), nous ne donnerons pas un chiffre figé, mais une fourchette d'estimation. Les hypothèses de calcul seront clairement affichées et modifiables directement par le lecteur — car cette transparence fait pleinement partie de notre démarche.

## 4. Travaux connexes et inspirations
* **FRA – Data explorer EU-MIDIS III** 
**Points forts** : données ouvertes et exportables, tri et filtres, plusieurs vues (carte, barres, tableau), étiquetage direct des valeurs. 
**À améliorer** : pas de filtre par religion ni par motif de l'acte ; taille d'échantillon et marges d'erreur absentes ; jargon non expliqué (« INR ») ; public expert.
* **Ministère de l'Intérieur – Bilan des actes antireligieux 2025** 
**Points forts** : longue série temporelle (2010-2025), distinction par religion et par type d'atteinte. 
**À améliorer** : graphiques statiques ; la sous-estimation est mentionnée dans le texte mais jamais représentée visuellement ; pas de données brutes réutilisables.
* **CNCDH – « Les Essentiels » du rapport sur la lutte contre le racisme** 
**Points forts** : met déjà en regard chiffres enregistrés et enquêtes de victimation ; format synthétique accessible. 
**À améliorer** : infographie statique en PDF ; l'écart est donné en chiffres isolés plutôt que représenté visuellement ; l'islamophobie n'est pas isolée.

## 5. Organisation du groupe
**Communication**: groupe WhatsApp pour la coordination quotidienne. Nous proposons d'utiliser aussi les **Issues GitHub** pour suivre les tâches (une issue par tâche, assignée à un membre), afin de garder une trace dans le dépôt.

**Jalons** : 15/12 séance et retours (peer-review) · 06/01 séance et retours · 12/01 soutenance · 23/01 (23h59) rendu final.

**Répartition des rôles** (non exclusifs, chacun contribue au code et à la conception) : à travailler.