# Suivi des heures

Application web (un seul fichier HTML, `index.html`) pour suivre les heures travaillées d'un personnel de jour, à partir de l'export journalier de la pointeuse. Dérivée de l'onglet Pointage du planning des équipes.

## Mise en place

1. Copier `index.html` et `suivi-heures-data.json` (base vierge) dans un dossier partagé.
2. Ouvrir `index.html` dans Google Chrome ou Microsoft Edge, indiquer son nom puis « Ouvrir un fichier des heures… » et choisir `suivi-heures-data.json` (ou le glisser sur la page).
3. Activer la sauvegarde une fois (bouton dans le bandeau) : la version précédente est copiée dans `suivi-heures-sauvegarde.json` à chaque enregistrement.

Une seule personne à la fois modifie le fichier ; les autres le voient en lecture seule et peuvent reprendre la main quand il est libéré.

## Onglet Pointage

- Coller l'export de la pointeuse : la date est lue dans l'en-tête (« Data 16 12 2026 »), chaque ligne est rattachée à l'agent par son matricule (zéros de tête ignorés) et les heures sont la colonne « Heur Trav », en heures,minutes converties en heures décimales (« 7,30 » = 7,5 h). Une ligne sans heures vaut 0 h.
- Aperçu avant import : agents reconnus, matricules inconnus, heures prévues et écarts. « Créer les fiches agent » ajoute les matricules inconnus avec le nom lu sur la pointeuse (à corriger ensuite).
- Tableau du mois : heures pointées jour par jour, total de chaque semaine, total du mois, prévu des jours importés et écart. Écarts en rouge, week-ends et jours fériés grisés, « ? » quand un agent attendu manque dans un jour importé. Export vers Excel par copier-coller.
- Un jour importé peut être supprimé ; un nouvel import du même jour remplace le précédent.

## Onglet Agents

- Matricule, nom, prénom, service (regroupement dans le tableau), « Parti » pour masquer un agent qui a quitté le service.
- Import d'une liste depuis Excel : `matricule;nom;prénom;service`.
- Heures prévues par jour de la semaine (par défaut 7 h du lundi au vendredi, 0 le week-end) et jours fériés non travaillés.

## Format du fichier

`{ application: "suivi-heures", format, revision, modifie_le, modifie_par, verrou, parametres: { h: [dim…sam], feries }, agents: { id: {mat, nom, prenom, service, archive} }, mois: { "AAAA-MM": { pt: { agentId: { date: { h, t, k } } } } } }`
