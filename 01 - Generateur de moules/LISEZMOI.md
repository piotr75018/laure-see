# Générateur de moules — mode d'emploi

Un outil pour couler des plaques de plâtre de plusieurs formats (du 10 × 15 cm à l'A3, jusqu'à environ 46 × 46 cm avec le kit actuel), avec **un seul coffrage réutilisable**.

## Le principe : un coffrage « en moulinet »

- **4 règles alu creuses identiques** (50 × 15 mm, 50 cm de long) posées sur la tranche, sur la table.
- Chaque règle bute contre la face intérieure de la suivante, puis la dépasse : vu de dessus, cela forme un **moulinet**.
- En faisant glisser les règles, on obtient le rectangle voulu.
- **4 cavaliers d'angle** imprimés en 3D se posent par-dessus les angles, dos en haut. Ils gardent les règles d'équerre.
- **4 serre-joints couchés** bloquent et ferment les angles : le bec passe dans le trou du cavalier et dans le trou de la règle juste dessous, la mâchoire appuie sur la paroi extérieure du cavalier.
- Au fond, comme d'habitude : **la feuille imprimée, encre vers le haut**. Le plâtre coule dessus et l'encre se transfère.

## Ouvrir l'outil

Double-cliquez sur **`generateur-moules.html`**. Il s'ouvre dans votre navigateur et fonctionne sans Internet.

1. Choisissez un format en cliquant sur un bouton (16×22, A4, grand aigle…), ou tapez la largeur, la hauteur et l'épaisseur.
2. Vérifiez les réglages du coffrage. Ils ne se règlent qu'une fois : ce sont ceux de votre kit.
3. Regardez **le montage en 3D**, en haut de la page. Il s'ouvre sur le coffrage monté, prêt à couler. Le bouton ▶ Lecture rejoue les 8 étapes du procédé avec les cotes et les quantités du format choisi. ◀ et ▶▶ passent d'une étape à l'autre, et le curseur permet d'avancer à la main. Pour regarder : glisser pour tourner, molette pour zoomer, double-clic pour recadrer.
4. Lisez les **alertes** en orange.
5. **Imprimer la fiche** : c'est la feuille à garder à l'atelier pour ce format.
6. Téléchargez les fichiers `.stl` et imprimez-les en 3D. Les cavaliers servent pour tous les formats : on ne les imprime qu'une fois.

## Fabriquer le kit (une seule fois)

| Quoi | Où / comment |
|---|---|
| 4 règles alu creuses, **50 cm**, section 50 × 15 mm | Deux règles Taliaplast de 1 m coupées en deux. Les 4 doivent être identiques. Avec 50 cm, le format maximal est d'environ 46,6 cm de côté. |
| Un trou dans chaque règle | **6,8 × 11,3 mm** dans la tranche du haut, centré, à 25 mm du bout qui bute contre la règle voisine. Le petit côté est dans le sens de la règle. Percer puis mettre aux cotes à la lime, avec le trou du cavalier comme gabarit. |
| 4 serre-joints | Serre-joints à bec de 11 × 6,5 mm (MAXPOWER), utilisés couchés. |
| Une surface plane | Une table bien plane, ou un panneau mélaminé. |
| 4 cavaliers d'angle | Fichier `cavalier-angle…stl`, à imprimer **4 fois**. |
| Accroche par aimants | Une **barre d'acier pleine** de section carrée (30 × 30 mm), bien droite, assez longue pour traverser le moule et reposer sur les deux potences : 55 cm pour tous les formats du kit (≈ 3,9 kg). **2 potences** (`potence-appui…stl`), **1 contre-forme** (`contreforme…stl`), 3 vis papillon M4 × 20 et 3 inserts filetés M4 en laiton, à poser à chaud. |
| De la pâte à modeler (plastiline) | Pour faire un petit boudin d'étanchéité au pied des règles. |
| Démoulant | Savon noir, huile ou démoulant pour plâtre, passé sur les règles. |

**Important :** mesurez l'épaisseur réelle de vos règles au pied à coulisse et tapez-la dans l'outil **avant** d'imprimer les cavaliers. Les rainures sont calculées sur cette mesure.

**Épaisseur maximale de la plaque :** côté plâtre, les parois des cavaliers ne descendent que de 17 mm, pour rester au-dessus du plâtre. Côté extérieur, elles descendent de 40 mm et tiennent mieux les règles. Avec des règles de 5 cm, la plaque fait au plus 3 cm. L'outil affiche une alerte au-delà.

## Couler une plaque, pas à pas

1. **La feuille.** Imprimez l'image au format donné par la fiche. La feuille dépasse de 15 mm tout autour : les règles se posent sur cette marge, ce qui tient la feuille à plat et évite que le plâtre passe dessous. Si vous préférez « bord à bord », mettez la marge à 0. Pensez au **miroir** : le transfert inverse la gauche et la droite.
2. **La feuille sur la table**, encre vers le haut.
3. **Les règles en moulinet** autour de l'image, avec les cavaliers posés sur les 4 angles, dos en haut. Faites glisser les règles jusqu'aux dimensions intérieures de la fiche.
4. **L'équerre.** Mesurez les deux diagonales intérieures : elles doivent être égales à la valeur de la fiche.
5. **Les serre-joints.** Couchez un serre-joint sur chaque angle : le bec dans le trou du cavalier et de la règle, la mâchoire contre la paroi extérieure du cavalier. Serrez : l'angle est bloqué et fermé.
6. **Écrivez HAUT au crayon** sur la règle qui correspond au haut de l'image.
7. **L'étanchéité.** Faites un boudin de pâte à modeler à l'extérieur, au pied des règles. Passez le démoulant sur les faces intérieures des règles, sans en mettre sur la feuille.
8. **La gâchée.** Pesez le plâtre et l'eau indiqués par la fiche (une marge de 10 % est déjà comprise). Versez toujours le plâtre dans l'eau.
9. **Le pont** (accroche par aimants). La barre d'acier, les 2 potences et la contre-forme forment un seul pont. Glissez la barre dans le fourreau de la première potence, dans la contre-forme, puis dans le fourreau de la seconde, tournée d'un demi-tour (la patte courte toujours côté plâtre). Passez du démoulant sur le relief. Posez le pont sur le moule : chaque potence chevauche une règle de côté. Faites coulisser les potences sur la barre pour qu'elles tombent bien sur les règles, centrez la contre-forme (la fiche donne l'écart entre chaque bout et les règles) et serrez les 3 vis papillon : la barre est serrée dans le fourreau fermé des potences, qui l'enveloppe sur ses quatre faces, et la contre-forme est plaquée sous la barre. Elle ne peut ni tourner, puisque la barre est carrée, ni flotter. Enfin, faites glisser le pont le long des règles jusqu'à la distance donnée par la fiche, mesurée entre la règle HAUT et la barre à chaque bout. Le pont reste réglé d'une plaque à l'autre, tant que le format ne change pas.
10. **La coulée.** Coulez doucement à côté de la contre-forme, jusqu'à ce que le plâtre **effleure le dessous de sa bordure** : c'est elle qui donne le niveau. Sans contre-forme (accroche par inserts), repérez au crayon sur les règles la hauteur donnée par la fiche, mesurée depuis la table. Tapotez ensuite la table pour faire remonter les bulles. Le fond du relief est en pointe douce : l'air glisse vers les bords au lieu de rester coincé dessous.
11. **Les inserts d'accroche** (si vous avez choisi les inserts plutôt que les aimants). Quand le plâtre devient crémeux, enfoncez-les dans le dos, à fleur, aux positions de la fiche. La **petite encoche** se tourne vers la règle HAUT. Collez d'abord un morceau de ruban de masquage sur l'insert pour que le plâtre ne bouche pas le trou de serrure. Retirez-le après la prise.
12. **Le démoulage.** Une fois la prise faite, soulevez le pont d'un bloc, bien droit. Desserrez ensuite les serre-joints, retirez les cavaliers puis faites glisser les règles vers l'extérieur. Décollez la feuille.

## Accroche par aimants : le plat d'acier

Le principe : une seule contre-forme moule un seul creux, à l'horizontale, dans le dos de la plaque. On y colle **un seul plat d'acier**. Au mur, plusieurs aimants vissés entrent dans le creux et tiennent le plat : le dos du plâtre reste plaqué contre le mur.

- **La barre d'appui** sert de règle de référence : en acier plein, elle est lourde, rigide et droite. Serrée dans le fourreau des potences, elle repose sur les deux règles de côté, à la même hauteur, donc la contre-forme est à niveau. La contre-forme s'appuie sous la barre, plaquée par la vis : c'est le dessous de la barre qui fixe la profondeur du creux. Mesurez le côté réel de la barre au pied à coulisse et tapez-le dans l'outil avant d'imprimer la contre-forme.
- **Profondeur du creux** = épaisseur du plat d'acier + hauteur de l'aimant hors du mur − dépassement (0,2 mm par défaut). Grâce à ce petit dépassement, l'aimant touche l'acier avant que le plâtre touche le mur. Le plat repose sur un **appui** de 3 mm tout autour : c'est cet appui qui fixe la profondeur, pas l'épaisseur de colle. Au centre, une **cuvette** de 1,5 mm reçoit la colle.
- **L'acier** : de l'acier doux, qui attire l'aimant, par exemple un fer plat de 40 × 2 mm coupé à la longueur. Pas d'inox ni d'aluminium. Zingué ou galvanisé de préférence, parce que le plâtre est humide. Plus le plat est épais, mieux l'aimant tient.
- **La taille du plat** : en largeur, il doit dépasser le diamètre de l'aimant d'au moins 5 mm de chaque côté. En longueur, il loge les aimants côte à côte. L'outil les espace pour laisser la même marge de pose en largeur et en hauteur, et donne cette marge dans la fiche.
- **Le collage** : une fois le plâtre **sec** (plusieurs jours), dépoussiérez le creux, remplissez la cuvette de colle (époxy bicomposant ou mastic-colle MS polymère), pressez le plat à fond sur l'appui et essuyez. Contrôle : un aimant posé sur le plat doit dépasser très légèrement du dos (une règle posée en travers bascule à peine).
- **Tenue** : un aimant retient beaucoup moins de poids quand il est chargé de côté (la plaque glisse vers le bas) que quand on le tire droit. L'outil compte prudemment 15 % de la force annoncée sur la fiche de l'aimant, avec une marge de sécurité ×2, et règle le nombre d'aimants en conséquence (au moins 2, pour que l'œuvre ne tourne pas). C'est une estimation : **testez sur une plaque d'essai** avant d'accrocher une œuvre.

## Au mur

**Aimants** : vissez-les à la distance du bord du haut indiquée par la fiche, centrés sur la largeur de l'œuvre, alignés à l'horizontale et espacés comme sur la fiche. Présentez l'œuvre : les aimants entrent dans le creux et viennent se coller au plat d'acier.

**Inserts** : mettez une vis par insert (tête Ø 10 mm maximum, par exemple une vis 4 × 40 à tête ronde), en la laissant dépasser de 5 mm. Les vis doivent être espacées comme les inserts. Présentez la plaque, faites entrer les têtes dans les trous, puis laissez glisser vers le bas.

**Attention :** une plaque pèse lourd, environ 2 kg en 16 × 22 × 3 cm. Les accroches n'ont pas encore été testées en charge. **Testez-les sur une plaque d'essai** avant d'accrocher une pièce. Au-delà de 20 kg, prévoyez un tasseau ou un rail d'accrochage, et armez le plâtre (filasse ou toile de jute).

## Petits formats : le cadre d'une pièce

Si le format tient sur le plateau de l'imprimante 3D, l'outil propose aussi un **cadre imprimé d'un seul bloc**. Ses parois sont légèrement inclinées (la « dépouille ») : on le soulève simplement après la prise. Il remplace les règles, les cavaliers et les serre-joints. Renseignez la taille du plateau de votre imprimante dans l'outil.

## Calibrage, à faire une fois avant les cavaliers

La pièce de calibrage (`calibrage…stl`) se télécharge dans l'outil. Elle s'imprime vite et évite de rater 4 cavaliers.

### Buse neuve (0,4 mm)

Une buse neuve donne un trait régulier et des cotes fidèles : c'est le meilleur moment pour caler les jeux. Avant d'imprimer les pièces :
1. Lancez une première impression de nettoyage (le filament purge l'huile et les résidus de fabrication), ou purgez à la main.
2. Dans Bambu Studio, laissez cochée la **calibration dynamique du débit** au lancement de l'impression, ou faites une fois la calibration « Débit » du menu Calibration.
3. Imprimez la pièce de calibrage et les 2 cavaliers d'essai **avec cette buse**, puis notez les jeux retenus : ils ne valent que pour elle. Si vous changez de buse, ou quand elle s'use (au bout de plusieurs mois), refaites le calibrage.

### Pour être sûr que ça s'ajuste : deux jeux d'essai

Le bouton **« Cavalier d'angle · 2 jeux d'essai »** télécharge deux cavaliers, un **serré** (jeu des rainures et du trou réduits de 0,1 mm) et un **large** (augmentés de 0,1 mm). Imprimez-en un de chaque, essayez-les sur une règle et sur le bec du serre-joint, et gardez celui qui glisse sans forcer et sans jeu visible. Reportez ensuite ses jeux (indiqués dans le nom du fichier) dans les champs « Jeu des rainures » et « Jeu du trou », puis imprimez les 4 cavaliers. Le navigateur peut demander d'autoriser deux téléchargements.

- **Rangée du haut** : 5 rainures, de la largeur de la règle + 0,1 mm jusqu'à + 0,5 mm. Les parois font 4 mm, comme celles du cavalier, et sont imprimées dans le même sens.
- **Rangée du bas** : 4 trous pour le bec, de + 0,1 mm à + 0,4 mm.
- **Le chiffre gravé** est le jeu en dixièmes de mm : « 3 » veut dire 0,3 mm.

Glissez une règle dans chaque rainure. Gardez **la plus serrée qui glisse sans forcer** et tapez son jeu dans « Jeu des rainures ». Faites de même avec le bec du serre-joint dans les trous, et tapez le jeu dans « Jeu du trou ». Téléchargez ensuite les cavaliers.

## Réglages d'impression : Bambu Lab P1S, buse 0,2 mm, plaque PEI texturée

- **Dans Bambu Studio** : choisissez l'imprimante P1S avec la buse 0,2 mm, la plaque « Textured PEI Plate », et le profil de couche 0,10 mm proposé pour cette buse.
- **Matière** : PETG, ou PLA à défaut. Le plâtre chauffe un peu en prenant (environ 40 °C) : le PETG tient mieux. La plaque doit être propre et dégraissée.
- **Sens** : imprimez les pièces telles que le fichier les pose (dos du cavalier sur le plateau, rainures vers le haut), sans support.
- **Parois et remplissage** : 5 boucles de paroi, 25 % de remplissage (gyroïde). Avec une buse de 0,2 mm, les traits sont fins : 5 boucles font une paroi d'environ 1 mm.
- **Cotes** : laissez la compensation XY des contours et des trous à 0. Les jeux sont déjà dans le fichier, et c'est la pièce de calibrage qui les règle.
- **Pied d'éléphant** : gardez la compensation par défaut. Le dos du cavalier a aussi un petit chanfrein de 0,8 mm côté plateau.
- **Inserts** : 100 % de remplissage, sans support.
- **Potences** : couchées sur le flanc, telles que le fichier les pose : la rainure et le passage de la barre sont horizontaux, le passage de la barre est un trou carré dont le dessus se fait en pont (30 mm, sans difficulté en PETG), et le trou de vis est en goutte d'eau : tout s'imprime sans support. Le fourreau est fermé sur les quatre faces de la barre, pour durer. Le dessous reprend la forme des cavaliers (angles arrondis, bas des pattes arrondi, entrée de rainure adoucie). Imprimez-en 2, puis posez un insert fileté M4 dans le trou du dessus de chacune (voir plus bas).
- **Contre-forme** : debout, un bout sur le plateau, telle que le fichier la pose : la barre passe à la verticale, la cloche et la bordure sont des profils droits, le trou de vis est en goutte d'eau. Tout s'imprime sans support ; une bordure d'adhérence (brim) aide à la tenir droite. Posez ensuite un insert fileté M4 dans le trou du dessus (voir plus bas). Le bord du creux est arrondi, pour que le plâtre ne s'y écaille pas.
- **Inserts filetés M4** : chaque potence et la contre-forme ont, sur le dessus, un trou pour un insert en laiton moleté posé à chaud, puis un passage pour la vis jusqu'à la barre. Le diamètre du trou et la longueur de l'insert se règlent dans l'outil (par défaut Ø 5,6 mm et 8,1 mm, valeurs courantes pour du M4) : vérifiez-les sur la fiche ou au pied à coulisse avant d'imprimer. Pour poser l'insert : fer à souder vers 220 à 240 °C pour du PETG, l'insert sur la pointe, enfoncé droit et sans forcer jusqu'à affleurer, puis laisser refroidir sans y toucher.
- **Temps** : la buse de 0,2 mm est lente. Lancez la pièce de calibrage d'abord, puis les 4 cavaliers ensemble.

Le cavalier a une forme adoucie : angles arrondis vus de dessus, congé à la jonction du T, bas des parois arrondi et entrées des rainures adoucies pour guider la règle. Les faces des rainures et du trou restent planes et à la cote exacte.

## À compléter

- La référence exacte du plâtre et son taux de gâchée. Remplacez les 32 g d'eau pour 100 g de plâtre par la valeur de sa fiche technique.
- L'épaisseur réelle des règles et l'épaisseur de leur paroi (le bec doit arriver dans le creux).
- La taille du plateau de l'imprimante 3D.
- Les aimants choisis : diamètre, hauteur hors du mur une fois vissés (à mesurer), et force annoncée par le fabricant. Les valeurs par défaut (Ø 25 mm, 7 mm, 20 kg) sont des exemples.
- Le plat d'acier choisi (longueur, largeur, épaisseur) et le côté réel de la barre d'appui.
