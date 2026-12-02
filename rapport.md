# Rapport - Exploration et évaluation de tl;dv

**Membres :** Bernardo Gonçalves da Cruz et Alexandre Doe Langevin  
**Dépôt :** [Projet3_explo](https://github.com/CCcMoiadl/Projet3_explo)  
**Date de rédaction :** 2 décembre 2026  
**Technologie étudiée :** tl;dv, forfait gratuit uniquement

## 1. Besoin et portée du projet

Après un appel vidéo, il peut être difficile de retrouver une décision ou de se rappeler les tâches convenues. Nous souhaitons déterminer si les transcriptions et les résumés de tl;dv facilitent la révision de rencontres en français. Les utilisateurs visés sont les membres d'une équipe qui veulent consulter les informations échangées après une réunion.

La proposition prévoyait de tester tl;dv et Otter.ai dans les mêmes conditions. La mise en œuvre de deux outils demandant plus de temps que prévu, nous avons concentré les essais sur tl;dv. Otter.ai reste une alternative étudiée à partir de sa documentation. Nous ne prétendons donc pas comparer expérimentalement les performances des deux produits. L'approbation de ce changement de portée par l'enseignant n'est pas consignée dans les informations recueillies pour ce rapport.

Le projet porte sur la prise en main, la transcription, les notes générées, la consultation des passages et les limites en présence de perturbations sonores. Il ne comprend pas de développement logiciel, d'audit de sécurité ni de mesure statistique de précision. Les conversations étaient fictives ou sans informations confidentielles, et les participants avaient accepté l'enregistrement.

## 2. Veille et choix technique

### Recherche initiale

Nous avons utilisé ChatGPT et l'IA de Google pour obtenir des suggestions, puis consulté les sites de tl;dv, Otter.ai, Fireflies.ai et d'une solution de transcription associée à Gemini. La dénomination exacte de cette dernière et les dates de ces consultations initiales n'ont pas été consignées. Nous ne retenons pas ses caractéristiques comme éléments vérifiés de la comparaison.

Nous avons choisi tl;dv parce que son forfait gratuit permettait les essais souhaités et que son interface nous semblait ergonomique. Nous avons pu commencer rapidement, sans utiliser de période d'essai payante. Cette facilité de prise en main est une observation de notre équipe, et non une mesure comparative.

### Sources et fiabilité

Les deux références suivantes ont été consultées par Codex le **2 décembre 2026** pour compléter et vérifier la partie documentaire du rapport. Cette vérification est distincte de la recherche initiale de Bernardo.

| Référence | Information retenue | Appréciation de la fiabilité |
|---|---|---|
| [S1 - Aide officielle tl;dv : limites du forfait gratuit](https://intercom.help/tldv/en/articles/8919450-what-are-the-limits-of-the-free-plan) | Quotas des notes IA et conditions de conservation des enregistrements. | Source officielle pertinente pour les conditions commerciales; les limites doivent être recoupées avec le compte utilisé. Elle ne démontre pas la précision de l'outil. |
| [S2 - Otter.ai : forfaits et fonctionnalités](https://otter.ai/pricing) | Fonctionnalités et quotas annoncés pour Basic, utilisés dans la comparaison documentaire. | Source officielle pertinente pour l'offre publiée, mais commerciale. Elle ne permet pas de conclure à la qualité réelle des transcriptions. |

### Suivi de veille et conséquence

Nous n'avons pas assuré de suivi régulier des nouveautés pendant les essais. La recherche initiale constitue une démarche de découverte, mais pas une veille continue. Le [journal](journal.md) conserve une trace de vérification ponctuelle de l'aide officielle, effectuée avec Codex lors de la documentation.

La consultation de S1 a confirmé que les notes IA complètes et l'accès aux vidéos sont soumis à des limites. Conséquence pour le projet : préparer des captures locales, vérifier l'accès aux enregistrements avant la démonstration et ne pas généraliser nos courts essais à un usage gratuit prolongé.

## 3. Environnement d'essai et architecture

| Élément | Configuration utilisée |
|---|---|
| Matériel | Deux ordinateurs portables; modèles non consignés. |
| Système et navigateur | Windows et Google Chrome; versions non consignées. |
| Audio | Microphone d'un casque. Pour le test perturbé, les voix et les sons étaient captés par un seul microphone. |
| Visioconférence | Google Meet pour la plupart des essais; Microsoft Teams pour un essai avec capture sur l'appareil. |
| Accès tl;dv | Compte gratuit, extension et application de bureau selon le mode décrit dans le README. |
| Réseau | Connexion Internet nécessaire; débit et latence non mesurés. |
| Données | Échanges principalement en français, dans des situations fictives ou sans informations confidentielles. |
| Coût | Aucun abonnement tl;dv payé; matériel et connexion déjà disponibles. |

Le parcours fonctionnel observé est le suivant :

```text
Voix des participants
        |
        +--> Réunion Google Meet --> capture tl;dv
        |
        +--> Essai Teams --> enregistrement sur l'appareil par tl;dv
                                    |
                                    v
                         Service en ligne tl;dv
                                    |
                                    v
                 Enregistrement, transcription et notes
                                    |
                                    v
                  Consultation et vérification humaine
```

Pour Teams, la capture fournie montre le mode **« Enregistrement sur l'appareil »**, décrit dans l'interface comme enregistrant depuis le microphone sans rejoindre l'appel. Il ne s'agissait donc ni d'un assistant invité ni d'une importation manuelle de fichier. Cette précision corrige la description donnée initialement pendant la collecte des informations.

Le [README](README.md) fournit les étapes de préparation et de reproduction. Sa procédure Teams décrit toutefois un autre mode, avec assistant, et doit être adaptée pour reproduire exactement notre essai sur l'appareil. Les versions et réglages audio manquants limitent également la reproduction à l'identique.

## 4. Méthode et résultats des essais

Les essais sont qualitatifs. Les objectifs ci-dessous ont été rapportés par l'équipe, mais aucun seuil chiffré d'acceptation n'a été consigné avant les essais. Les critères initiaux de la proposition, comme quatre termes sur cinq ou un chronométrage, n'ont pas été mesurés. Nous distinguons donc les observations réalisées des mesures initialement prévues.

### Test 1 - Prise en main et fonctionnement normal

**Conditions et objectif :** réaliser un premier appel, comprendre le fonctionnement et vérifier que tl;dv enregistre correctement. L'attente était de pouvoir retrouver l'appel et consulter une transcription et un résumé correspondant aux échanges.

**Résultat obtenu :** l'enregistrement a fonctionné. À la lecture, nous avons jugé la transcription et le résumé précis et satisfaisants. Aucun relevé systématique des erreurs n'a été effectué.

**Preuve :** résultat conservé dans la bibliothèque tl;dv, selon le compte rendu de l'équipe. Aucun extrait local propre à ce premier appel n'a été fourni pour le rapport.

**Interprétation :** la mise en service était fonctionnelle et l'outil utilisable pour notre besoin de base. Ce constat ne permet pas de calculer un taux d'exactitude.

### Test 2 - Compréhension d'une conversation plus développée

**Conditions et objectif :** parler davantage dans un contexte fictif de projet et transmettre des informations à conserver, afin d'observer la compréhension générale et leur restitution dans les notes.

**Résultat obtenu :** nous avons jugé le résultat satisfaisant. La capture de la réunion intitulée « 25/11/2026-Meeting » montre des notes organisées par thèmes, notamment la méthode de gestion de projet et une discussion sur la préparation de patates douces. Les points sont associés à des horodatages.

**Preuve locale :** [P1 - Notes de la conversation](preuves/01-resume-conversation.png).

**Interprétation :** tl;dv a produit une synthèse structurée de sujets différents. Il ne s'agit pas d'un test formel de conservation de deux décisions et de deux tâches : aucune grille complète de référence n'a été fournie.

### Test 3 - Limites avec musique, voix simultanées et parole rapide

**Conditions et objectif :** identifier les limites en ajoutant de la musique, des voix simultanées et un débit très rapide. Alexandre, Bernardo et les sons en arrière-plan étaient captés par un seul microphone. L'essai visait à observer les erreurs, sans seuil de réussite prédéfini.

**Résultat obtenu :** la transcription contient plusieurs erreurs et des paroles coupées. L'attribution des intervenants est instable : une même personne peut être séparée en plusieurs intervenants, ou plusieurs voix regroupées. La capture montre notamment des fragments répartis entre « Speaker 00 » et « Speaker 01 ».

Le résumé reste lisible, mais n'est pas entièrement fidèle à la discussion principale. Il intègre des informations provenant des voix en arrière-plan. Par exemple, il mentionne que le travail vaut 50 points sur 350 dans l'évaluation du cours; l'équipe identifie cette information comme provenant de l'arrière-plan.

**Preuves locales :** [P2 - Transcription perturbée](preuves/02-transcription-bruit.png) et [P3 - Information d'arrière-plan dans les notes](preuves/03-resume-voix-arriere-plan.png).

**Interprétation :** un résumé clair peut contenir des informations non pertinentes pour la réunion principale. Le résultat dépend aussi du signal reçu : cet essai combine plusieurs perturbations et un seul microphone. Il ne permet pas d'isoler la responsabilité de la musique, du débit, du chevauchement ou de la captation. Aucune nouvelle exécution après correction n'a été rapportée.

### Test 4 - Enregistrement sur l'appareil pendant un appel Teams

**Conditions et objectif :** utiliser le mode d'enregistrement sur l'appareil de tl;dv pendant une réunion Teams et vérifier la récupération des informations.

**Résultat obtenu :** l'équipe juge le résultat bon et les informations correctement reprises.

**Preuve locale :** [P4 - Mode de capture utilisé](preuves/04-enregistrement-appareil.png). Cette capture prouve le mode sélectionné, pas la qualité de la sortie; cette dernière repose sur l'observation rapportée par l'équipe.

**Interprétation :** ce mode a répondu au besoin dans l'essai réalisé. Nous n'avons pas mesuré sa qualité par rapport à la capture avec assistant.

### Consultation des informations après l'appel

Les notes contiennent des liens vers les moments correspondants de la réunion. Un clic permet de retrouver le passage et de lire la transcription pour vérifier les notes. Nous avons trouvé cette navigation rapide et utile.

Aucun temps précis n'a été mesuré et aucune comparaison chronométrée avec une réécoute complète n'a été réalisée. Nous ne pouvons donc pas quantifier un gain de temps. En cas de doute sur la transcription, la réécoute de l'audio reste nécessaire.

### Essais complémentaires consignés au journal

Le journal rapporte aussi des essais de sons incohérents et de changement de langue. Il décrit une production de texte pour les sons incohérents et une adaptation partielle avec perte de précision pour le changement de langue. Faute d'extraits de référence et de preuves locales associés à ces variantes, nous ne leur attribuons pas de mesure ni de conclusion supplémentaire.

## 5. Comparaison documentaire avec Otter.ai Basic

Otter.ai n'a pas été testé. Ses caractéristiques viennent de S2; celles de tl;dv reposent sur nos observations et sur S1. Les informations documentaires sont celles consultées le 2 décembre 2026 et peuvent évoluer.

| Critère | tl;dv gratuit | Otter.ai Basic |
|---|---|---|
| Coût de départ | Gratuit pendant tous nos essais. | Offre gratuite annoncée [S2]. |
| Français | Transcription et notes en français observées dans nos essais. | Français annoncé parmi les langues de transcription [S2]; qualité non testée. |
| Visioconférence | Meet et capture sur l'appareil pendant Teams utilisés par l'équipe. | Compatibilité Meet, Teams et Zoom annoncée [S2]. |
| Limites principales | Notes IA complètes pour les dix premières réunions, puis limitées aux dix premières minutes; conservation des enregistrements pendant trois mois et archivage après trois jours [S1]. | 300 minutes de transcription par mois, 30 minutes par conversation et trois imports de fichiers sur la durée du compte [S2]. |
| Facilité et qualité réelles | Prise en main jugée rapide; résultats satisfaisants en conditions normales et erreurs en conditions perturbées. | Non évaluées par notre équipe. |

Cette comparaison montre qu'Otter.ai est une alternative crédible, mais ne démontre pas la supériorité de tl;dv. Notre choix repose sur son adéquation à nos essais et sur notre expérience de prise en main.

## 6. Recommandation technique

Nous recommandons **l'adoption de tl;dv sous conditions** pour aider à prendre des notes dans des rencontres d'équipe ou des réunions de travail. Les notes nous ont paru pertinentes en conditions normales et les liens horodatés facilitent la vérification des passages.

Les conditions recommandées sont les suivantes :

- Obtenir l'accord des participants et vérifier que les données peuvent être confiées au service et partagées avec les destinataires prévus.
- Utiliser une captation claire, réduire les voix et la musique en arrière-plan et limiter les prises de parole simultanées.
- Vérifier les décisions, les responsables et les échéances avant de diffuser un compte rendu; réécouter les passages ambigus.
- Contrôler les quotas, l'accès aux preuves et la conservation offerte par le forfait avant un usage régulier.

L'outil apporte une aide à la consultation, mais les résultats ne justifient pas de considérer ses notes comme un compte rendu automatiquement validé. Notre cas limite montre qu'il peut retenir une information de l'arrière-plan tout en produisant un texte lisible.

Le forfait gratuit a suffi pour nos essais. Un usage prolongé peut demander un forfait différent selon les besoins; nous n'avons pas évalué les offres payantes. Le matériel, l'accès Internet et le temps de validation humaine restent nécessaires. Nos observations ne permettent pas d'affirmer une précision universelle, un gain de temps chiffré ni une meilleure performance qu'Otter.ai.

## 7. Preuves locales et démonstration

Les quatre captures référencées sont conservées dans le dossier [preuves](preuves/) et peuvent être ouvertes sans accès à tl;dv. Les enregistrements complets restent dans la bibliothèque du service; leurs liens ne sont pas publiés dans le dépôt, conformément au choix déjà consigné dans le journal. Leur accès doit être vérifié avant la démonstration.

Si le service est indisponible, les captures permettent d'expliquer l'organisation des notes, la transcription perturbée, l'information d'arrière-plan et le mode de capture. Elles ne remplacent pas un enregistrement complet pour vérifier mot à mot l'ensemble des échanges. Tout résultat présenté à partir de ces preuves doit être annoncé comme **résultat enregistré**, et non comme exécution en direct.

Les dates exactes et les durées ne sont pas consignées pour tous les essais. P1 porte la date du 25 novembre 2026; le journal et le guide ont été documentés le 2 décembre. Nous ne supposons pas que tous les enregistrements ont eu lieu le même jour.

## 8. Contributions et utilisation des agents IA

| Membre | Contribution confirmée |
|---|---|
| Bernardo Gonçalves da Cruz | Recherche sur les solutions et leur adéquation au besoin. |
| Alexandre Doe Langevin | Réalisation des essais et observation des limites. |

ChatGPT et l'IA de Google ont servi à suggérer des solutions; nous avons ensuite consulté les sites des produits. Codex a aidé à structurer la présentation, le README, le journal et ce rapport. Pour ce rapport, il a lu les consignes et les documents du dépôt, recueilli nos observations question par question, interprété les captures fournies et vérifié S1 et S2.

Les clarifications ont notamment corrigé deux points : le résumé du test perturbé était lisible mais pouvait intégrer des informations d'arrière-plan, et l'essai Teams utilisait la capture sur l'appareil. Codex n'a pas exécuté les tests ni vérifié les enregistrements complets. Les résultats décrits restent les observations de l'équipe, appuyées par les captures lorsqu'elles sont disponibles. La technologie IA évaluée est tl;dv; les agents utilisés pour documenter le travail jouent un rôle distinct.
