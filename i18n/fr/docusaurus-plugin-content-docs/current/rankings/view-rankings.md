---
title: Consulter les classements
---

# Consulter les classements

Les classements d’un concours se trouvent dans la section **Classements**. Les types de classement affichés dépendent des classements, des catégories et des résultats configurés pour le concours.

![Vue des classements avec catégorie et filtres](../../../../../screenshots/fr/rankings.png)

## Sélectionner et filtrer un classement

1. Ouvrez le concours et sélectionnez **Classements**.
2. Choisissez la catégorie et, si cette option est disponible, le classement.
3. Utilisez les filtres proposés, par exemple le club, le site ou le jour de tir.
4. Vérifiez les résultats et le classement affiché.

Un classement peut être vide si aucun résultat correspondant n’a encore été saisi ou si les filtres ne renvoient aucune entrée. Effacez les filtres et vérifiez que l’administration du concours a configuré le classement.

Les critères de tri sont appliqués dans l'ordre configuré. Pour l'affichage et le tri, les champs numériques supplémentaires utilisent le même calcul global : somme, moyenne ou valeur de la manche avec le meilleur résultat. Si plusieurs résultats sont égaux, la première manche correspondante est retenue. Une valeur numérique supplémentaire manquante dans cette manche est affichée et triée comme 0.

Dans la configuration du classement, vous pouvez choisir la colonne normale des distinctions ou la variante compacte **Dist.**. Les deux affichent les mêmes valeurs.

## Enregistrer un classement au format PDF

Si votre rôle le permet, utilisez l’action PDF du classement. Avant l’exportation, vérifiez la catégorie sélectionnée et les filtres.

## Exporter un classement individuel en tableau

1. Sur la page des classements, sélectionnez les catégories et, si nécessaire, les filtres de club, de site et de date.
2. Pour un classement individuel, cliquez sur **Exporter le classement**.
3. Choisissez les colonnes souhaitées, y compris les champs de résultats supplémentaires.
4. Facultativement, ouvrez plusieurs **Filtres par colonne** et choisissez des valeurs textuelles ou un intervalle numérique ou de dates. Les filtres de colonnes différentes se combinent ; pour une colonne de texte, une des valeurs sélectionnées suffit. Sans sélection, toutes les valeurs sont incluses. Pour les dates de tir et les coups d'essai de plusieurs manches, une valeur correspondante suffit.
5. Choisissez CSV ou Excel, puis cliquez sur **Télécharger le fichier**.

Le fichier contient une ligne par entrée, même sans distinction. Plusieurs distinctions figurent ensemble dans la colonne correspondante. Les filtres de la page s'appliquent avant le calcul des rangs ; les filtres supplémentaires limitent ensuite les lignes exportées sans renuméroter les rangs. Les restrictions au propre club restent actives. Si plusieurs catégories sont sélectionnées, elles sont évaluées ensemble comme dans la vue du classement.

## Enregistrer plusieurs classements en ZIP

Pour un export direct, cliquez sur **PDF de toutes les catégories** pour le classement souhaité. Sans autre dialogue, un ZIP contenant exactement un PDF par catégorie avec des résultats est téléchargé. Les filtres de club, de stand et de date ainsi que les restrictions au propre club sont conservés ; l'onglet de catégorie actif ne limite pas cet export. Les catégories vides sont ignorées. La progression est affichée pendant la création.

Pour une répartition supplémentaire par club, stand ou date, utilisez l'export par lot :

Le dialogue propose uniquement les répartitions avec au moins deux valeurs distinctes dans les données actuellement filtrées et visibles pour vous. Les autres critères sont grisés et non sélectionnables. Si seuls les résultats de votre propre club sont visibles, **Club** reste toujours désactivé. Cette autorisation s'applique au chargement des options, à chaque PDF, aux classements généraux et à **PDF de toutes les catégories**. Sans club actuel, les utilisateurs soumis à cette restriction ne peuvent pas exporter. Si tous les critères sont désactivés, les classements généraux par catégorie peuvent toujours être exportés.

1. Cliquez sur **Export par lot** pour le classement souhaité.
2. Sous **Classement par**, sélectionnez le club, le stand de tir et/ou la date de tir. Les catégories sont toujours séparées automatiquement : un PDF est créé par club et par catégorie avec des résultats, par exemple. Plusieurs critères produisent un PDF par combinaison existante et par catégorie.
3. Activez ou désactivez **Inclure aussi un classement général par catégorie**. Un PDF supplémentaire sans la répartition sélectionnée est alors créé pour chaque catégorie avec des résultats.
4. Cliquez sur **Télécharger le ZIP**. Une fois tous les PDF créés, une archive ZIP est téléchargée pour être enregistrée.

L'export par lot couvre toutes les catégories indépendamment de l'onglet sélectionné. Les autres filtres s'appliquent à tous les PDF et aux classements généraux. Les restrictions au propre club restent actives. Les catégories et combinaisons sans résultats sont ignorées. Si une catégorie ou un critère sélectionné manque dans un résultat, un message d'erreur demande de compléter les données ou de modifier la répartition. En cas d'échec, aucune archive incomplète n'est téléchargée. Les actions PDF existantes restent disponibles.

## Détails des résultats

Si une vue détaillée du classement est proposée, ouvrez-la pour consulter les résultats correspondants. Les classements reflètent l’état des données enregistrées et la configuration. En cas d’écart, vérifiez d’abord les résultats, la catégorie et les filtres.

Suite : [Statistiques](statistics.md) · [Corriger les résultats](../results/editing-results.md)
