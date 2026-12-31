# Suivi des heures

Application web (un seul fichier HTML, `index.html`) pour suivre les heures travaillées d'un personnel de jour, à partir de l'export journalier de la pointeuse. Dérivée de l'onglet Pointage du planning des équipes.

## Mise en place

1. Copier `index.html` et `suivi-heures-data.json` (base vierge) dans un dossier partagé.
2. Ouvrir `index.html` dans Google Chrome ou Microsoft Edge, cliquer sur « Connecter la base… » et choisir `suivi-heures-data.json` (ou le glisser sur la page). Aux ouvertures suivantes, un bouton propose directement la dernière base.

L'enregistrement est automatique, sans compte ni verrou. Si un autre poste a modifié la base entre-temps, elle est rechargée au lieu d'être écrasée et un message invite à refaire la dernière saisie. Il n'y a pas de copie de sauvegarde automatique.

## Onglet Pointage

- Coller l'export de la pointeuse : la date est lue dans l'en-tête (« Data 16 12 2026 »), chaque ligne est rattachée à l'agent par son matricule (zéros de tête ignorés) et les heures sont la colonne « Heur Trav », en heures,minutes converties en heures décimales (« 7,30 » = 7,5 h). Une ligne sans heures vaut 0 h.
- Aperçu avant import : agents reconnus, matricules inconnus, heures prévues et écarts. « Créer les fiches agent » ajoute les matricules inconnus avec le nom lu sur la pointeuse (à corriger ensuite).
- Mois affiché en grand au-dessus du tableau, toujours visible en descendant ; flèches et « Aujourd'hui » pour changer de mois.
- Tableau du mois : heures pointées jour par jour, total du mois. Écarts en rouge, week-ends et jours fériés grisés, « ? » quand un agent attendu manque dans un jour importé. Export vers Excel par copier-coller.
- Un jour importé peut être supprimé ; un nouvel import du même jour remplace le précédent.
- Un clic sur la case d'un agent la met en CP, un deuxième en HM1, un troisième revient à l'initial. Un jour en CP ou HM1 compte 0 h, sans écart ; le pointage éventuel reste en base et revient au troisième clic.
- Équipes au forfait (case « Forfait » de l'onglet Agents, FORFAIT par défaut) : pas de pointage, 7 h remplies d'office chaque jour travaillé jusqu'à la veille, réglables.
- Total du mois, sous les équipes : une ligne par équipe puis le total général, hors machines.
- Facturation machine, sous les équipes : pour ITON, SAMMT et ALPA, une ligne par machine. Les heures se tapent dans les cases (« 7,5 » ou « 7h30 »), avec totaux par jour, mois, site et général. Sites et machines : constantes `SITES` et `MACHINES` de `index.html`.
- Les dates et les noms restent visibles au défilement ; la ligne et la colonne de la case survolée ou en cours de saisie sont en surbrillance.

## Onglet Agents

- Matricule, nom, prénom, équipe (regroupement dans le tableau), ordre réglable par les flèches, « Parti » pour masquer un agent. Les matricules manquants ou en double sont signalés.
- À l'import d'un pointage, deux fiches au même matricule sont départagées par le nom ; une fiche sans matricule est reconnue par son nom et reçoit le matricule de la pointeuse.
- Import d'une liste depuis Excel : `matricule;nom;prénom;équipe`.
- « Parti » demande le dernier jour de présence (`fin`) : l'historique reste visible jusqu'à cette date, l'agent disparaît des mois suivants. « Supprimer » retire la fiche et son historique du tableau.
- Heures prévues par jour de la semaine, une ligne par équipe (par défaut 7 h du lundi au vendredi, 0 le week-end) et jours fériés non travaillés.

## Format du fichier

`{ application: "suivi-heures", format, revision, modifie_le, parametres: { h: [dim…sam], feries, eq: { équipe: [dim…sam] }, fo: { équipe au forfait: [dim…sam] } }, agents: { id: {mat, nom, prenom, service (équipe), ord, archive, fin} }, mois: { "AAAA-MM": { pt: { agentId: { date: { h, t, k } } }, cd: { agentId: { date: code } }, mc: { "SITE|MACHINE": { date: heures } } } } }`
