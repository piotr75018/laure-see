# Générateur de moules — mode d'emploi

Un outil pour couler des plaques de plâtre de **n'importe quel format** (du 10 × 15 cm au grand aigle 75 × 105 cm), avec **un seul coffrage réutilisable**.

## Le principe : un coffrage « en moulinet »

- **4 planches mélaminées identiques** (les « rives ») posées à plat sur la table, sur la tranche.
- Chaque rive bute contre la face intérieure de la suivante, puis la dépasse : vu de dessus, cela forme un **moulinet**.
- En faisant glisser les rives, on obtient le rectangle voulu.
- **4 cavaliers d'angle** imprimés en 3D se posent par-dessus les angles. Ils gardent les rives d'équerre et les empêchent de s'écarter. Il n'y a ni vis ni serre-joint.
- Au fond, comme d'habitude : **la feuille imprimée, encre vers le haut**. Le plâtre coule dessus et l'encre se transfère.

## Ouvrir l'outil

Double-cliquez sur **`generateur-moules.html`**. Il s'ouvre dans votre navigateur et fonctionne sans Internet.

1. Choisissez un format en cliquant sur un bouton (16×22, A4, grand aigle…), ou tapez la largeur, la hauteur et l'épaisseur.
2. Vérifiez les réglages du coffrage. Ils ne se règlent qu'une fois : ce sont ceux de votre kit.
3. Regardez **le montage en 3D**, en haut de la page. Il s'ouvre sur le coffrage monté, prêt à couler. Le bouton ▶ Lecture rejoue les 8 étapes du procédé avec les cotes et les quantités du format choisi. ◀ et ▶▶ passent d'une étape à l'autre, et le curseur permet d'avancer à la main. Pour regarder : glisser pour tourner, molette pour zoomer, double-clic pour recadrer.
4. Lisez les **alertes** en orange.
5. **Imprimer la fiche** : c'est la feuille à garder à l'atelier pour ce format.
6. Téléchargez les fichiers `.stl` et imprimez-les en 3D. Les cavaliers et la pige servent pour tous les formats : on ne les imprime qu'une fois.

## Fabriquer le kit (une seule fois)

| Quoi | Où / comment |
|---|---|
| 4 rives mélaminées, **120 × 8 cm** | Planches mélaminées blanches, découpées en bandes au magasin (Castorama coupe sur place). Les 4 doivent être identiques. 120 cm suffisent jusqu'au grand aigle. |
| Une surface plane | Une table bien plane, ou un panneau mélaminé. Pour le grand aigle, il faut au moins 95 × 125 cm. |
| 4 cavaliers d'angle | Fichier `cavalier-angle…stl`, à imprimer **4 fois**. |
| 1 ou 2 piges de niveau | Fichier `pige-niveau…stl`. Il faut une pige par épaisseur de plaque. |
| De la pâte à modeler (plastiline) | Pour faire un petit boudin d'étanchéité au pied des rives et aux angles. |
| Démoulant | Savon noir, huile ou démoulant pour plâtre, passé sur les rives. |

**Important :** mesurez l'épaisseur réelle de vos planches au pied à coulisse (souvent 16 ou 18 mm) et tapez-la dans l'outil **avant** d'imprimer les cavaliers. Les rainures sont calculées sur cette mesure.

## Couler une plaque, pas à pas

1. **La feuille.** Imprimez l'image au format donné par la fiche. La feuille dépasse de 15 mm tout autour : les rives se posent sur cette marge, ce qui tient la feuille à plat et évite que le plâtre passe dessous. Si vous préférez « bord à bord », mettez la marge à 0. Pensez au **miroir** : le transfert inverse la gauche et la droite.
2. **La feuille sur la table**, encre vers le haut.
3. **Les rives en moulinet** autour de l'image, avec les cavaliers posés sur les 4 angles, rainures vers le bas. Faites glisser les rives jusqu'aux dimensions intérieures de la fiche.
4. **L'équerre.** Mesurez les deux diagonales intérieures : elles doivent être égales à la valeur de la fiche.
5. **Écrivez HAUT au crayon** sur la rive qui correspond au haut de l'image.
6. **L'étanchéité.** Faites un boudin de pâte à modeler à l'extérieur, au pied des rives et dans les angles. Passez le démoulant sur les faces intérieures des rives, sans en mettre sur la feuille.
7. **La gâchée.** Pesez le plâtre et l'eau indiqués par la fiche (une marge de 10 % est déjà comprise). Versez toujours le plâtre dans l'eau.
8. **La coulée.** Posez la pige à cheval sur une rive. Coulez doucement jusqu'à ce que le plâtre **effleure la pointe de la pige**, puis tapotez la table pour faire remonter les bulles.
9. **Les inserts d'accroche.** Quand le plâtre devient crémeux, enfoncez-les dans le dos, à fleur, aux positions de la fiche. La **petite encoche** se tourne vers la rive HAUT. Collez d'abord un morceau de ruban de masquage sur l'insert pour que le plâtre ne bouche pas le trou de serrure. Retirez-le après la prise.
10. **Le démoulage.** Une fois la prise faite, retirez les cavaliers puis faites glisser les rives vers l'extérieur. Décollez la feuille.

## Au mur

Mettez une vis par insert (tête Ø 10 mm maximum, par exemple une vis 4 × 40 à tête ronde), en la laissant dépasser de 5 mm. Les vis doivent être espacées comme les inserts. Présentez la plaque, faites entrer les têtes dans les trous, puis laissez glisser vers le bas.

⚠️ Une plaque pèse lourd : environ 2 kg en 16 × 22 × 3 cm, environ 60 kg en grand aigle de 4 cm. Les inserts n'ont pas encore été testés en charge. **Testez-les sur une plaque d'essai** avant d'accrocher une pièce. Au-delà de 20 kg, prévoyez un tasseau ou un rail d'accrochage, et armez le plâtre (filasse ou toile de jute).

## Petits formats : le cadre d'une pièce

Si le format tient sur le plateau de l'imprimante 3D, l'outil propose aussi un **cadre imprimé d'un seul bloc**. Ses parois sont légèrement inclinées (la « dépouille ») : on le soulève simplement après la prise. Il remplace les rives et les cavaliers. Renseignez la taille du plateau de votre imprimante dans l'outil.

## Réglages d'impression 3D conseillés

- **Matière** : PETG, ou PLA à défaut. Le plâtre chauffe un peu en prenant (environ 40 °C) : le PETG tient mieux.
- **Cavaliers et pige** : 3 périmètres, 20 % de remplissage, sans support. Imprimez-les tels que le fichier les pose.
- **Inserts** : 100 % de remplissage, sans support.
- **Si une rainure force sur la planche**, augmentez le « jeu des rainures » dans l'outil (0,5 → 0,8 mm) et réimprimez.

## À compléter

- La référence exacte du plâtre et son taux de gâchée. Remplacez les 32 g d'eau pour 100 g de plâtre par la valeur de sa fiche technique.
- L'épaisseur réelle des planches.
- La taille du plateau de l'imprimante 3D.
