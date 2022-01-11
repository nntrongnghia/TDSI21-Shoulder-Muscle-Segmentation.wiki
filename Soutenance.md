15 min présentations - 15 minutes de questions (environ 15 diapos)

INTRO - c'est quoi le sujet ? pk on m'a demandé de faire ça (quelles sont les difficultés du domaine ? pk on utilise nnUnet ? -> pas assez de données, déployer des réseaux 3D c'est difficile car il y a besoin de bcp de mémoire donc des astuces sont mises en place -> nnUNet)

Comment ça tourne en 3D -> quelles sont les VALEURS du nombre de réseau, le nombre de batches, stratégie en inférence, le nombre de réseau... (quelles sont les optimisations faites ?)

Montrer les courbes de loss, montrer les métrics + avoir un retard critique dessus


RAPPORT 4 pages max latex (overleaf)
faire un notebook pour pouvoir refaire la chaine -> load notre model, inférence, évaluer le modèle, afficher les métrics et un deuxième notebook entrainement aussi avec conversion des données dans le bon format d'abord


Plan :
1. Introduction : Expliquer le contexte  et les objectifs du projet (Guillaume)

2. Méthodes : 
- UNet 2D et 3D (Guillaume)
- UNet 3D cascade (Nghia)
- TransUNet 2D et 3D (Nghia)
- Preprocessing (Clément)
- Postprocessing (Clément)
- Data augmentation (Clément)

3. Inference et évaluation (Nghia)
- Comment l'inférence est effectué ? (data aug on the fly ?)
- Les métrics d'évaluation (Dice, HD, ASSD)

4. Expériences et résultats
- cross validation, résultats, comments (Guillaume)
- Sous-partie : RMSprop, résultat, comments (Clément)

5. Conclusion (Clément - Guillaume)
Bibliographieeeeeeeeeeeeeeeeeeeeeeee