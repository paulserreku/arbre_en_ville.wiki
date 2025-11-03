# 3.1 Objectif et mise en œuvre
Afin de mettre en place cette analyse, il est d’abord nécessaire de répertorier toutes les données disponibles sur la commune. Pour cela, après une demande, la société Arbonaute a transmis un fichier shape contenant les données géoréférencées du recensement terrain des arbres urbains à Arcachon. Une fois ces données acquises, l’objectif était d’étendre cette analyse à l’ensemble des arbres présents sur la commune, c’est-à-dire les arbres situés sur le domaine public, ainsi que ceux sur les parcelles privées. Pour cela, les données LIDAR fournies par l’IGN ont été utilisées et mis en place une méthode d’analyse décrite dans la Figure 3 

<figure align="center">
  <img src="https://github.com/user-attachments/assets/e2177eef-dd5e-4a6f-8059-037ca13e3d5f" 
       alt="Logigramme de détection, de classification et modélisation des arbres urbains sur la commune d’Arcachon (33)" 
       width="60%">
  <figcaption><strong>Figure 3 –</strong> Logigramme de détection, de classification et modélisation des arbres urbains sur la commune d’Arcachon (33).</figcaption>
</figure>

# 3.2 Utilisation des données LIDAR
## 3.2.1 Principe général de fonctionnement
Le Lidar (Light Detection and Ranging) est une technique d’imagerie active dont la source émettrice est un laser et le détecteur un télescope. Elle peut être utilisée pour mesurer la hauteur de la canopée par rapport à la surface du sol ou encore la profondeur de l’eau par rapport à la surface de l’eau. Concrètement, les capteurs actifs émettent un rayonnement dans le domaine optique et mesurent la partie réfléchie par la cible. Il est alors possible de connaître la distance précise entre le capteur et un objet. Les données que l’on exploite proviennent d’un LIDAR dit à haute densité, c’est-à-dire qu’il envoie des centaines de milliers d’impulsions par seconde. Toutes ces mesures sont ensuite collectées et traitées pour créer un modèle 3D de l’environnement, appelé un nuage de points.
## 3.2.2 Données fournies
Les données brutes LiDAR HD sont des nuages de points diffusés au format binaire standard LAS, respectant les spécifications de l’ASPRS (American Society for Photogrammetry and Remote Sensing). L’IGN fournit des blocs d’acquisition LIDAR HD. Ces blocs sont des carrés de 50 km de côté (Figure 10), découpés en dalles LAZ de 1 km de côté. Pour chaque dalles, la densité minimale de la couverture est de 10 impulsions/m2. Associé à un dispositif GNSS qui donne la localisation de l’avion, les données sont spacialisées, et diffusée dans le système légal de référence associé à son territoire. Pour la France métropolitaine, il s’agit d’une projection Lambert 93. Chaque point du nuage possède les attributs suivants :
* les coordonnées X, Y, Z avec un précision de 50 cm d’Erreur Moyenne Quadratique (EMQ) en planimétrie (coordonnées X et Y) et 10 cm d’EMQ en altimétrie (Z);
* l’intensité du signal retour lors de l’acquisition. Cela permet de déterminer la nature de l’objet, la surface de l’objet rencontré et la nature de ce dernier.
* la nature et le rang de l’écho qui correspond au rang de l’écho retour du signal (1er, 2nd, 3ème) et le nombre d’écho retour total pour l’impulsion.
* l’angle de scan représente l’angle entre le faisceau émis lors de l’acquisition du point et le 0° de l’instrument
* la classification des points : 11 classes respectant les spécifications ASPRS.
# 3.3 Traitement des données
## 3.3.1 Préparation des données
Les données utilisées proviennent de relevés LiDAR, à partir desquels trois modèles ont été produits
Figure 4 :
* MNT (Modèle Numérique de Terrain) : altitude du sol,
* MNS (Modèle Numérique de Surface) : hauteur de la surface (végétation, bâtiments...),
* CHM (Canopy Height Model) : différence entre MNS et MNT, représentant la hauteur réelle de la végétation.
## 3.3.2 Détection des cimes d’arbres
Les cimes ont été identifiées comme des points hauts locaux dans le CHM. Une fenêtre circulaire permet de chercher les maxima dans un rayon adapté à la taille attendue des arbres. Un seuil de hauteur minimale est appliqué pour ne garder que les arbres et exclure les buissons ou autres objets bas.

<figure align="center">
  <img src="https://github.com/user-attachments/assets/a4491be5-e8b4-4c20-a563-90ee39eeaaba"
       alt="Illustration du principe de création du MNC à partir des MNS et MNT d’après Bonnet [2009]"
       width="70%">
  <figcaption><strong>Figure 4 –</strong> Illustration du principe de création du MNC à partir des MNS et MNT d’après Bonnet [2009].</figcaption>
</figure>

## 3.3.3 Délimitation des couronnes
Les couronnes des arbres sont construites à partir des cimes détectées. Un pixel est ajouté à une couronne si sa hauteur est suffisante par rapport au sol, et si la différence de hauteur avec le pixel précédent n’est pas trop forte. La taille maximale des couronnes est limitée pour éviter qu’elles deviennent trop grandes ou qu’elles fusionnent entre elles.
## 3.3.4 Calcul des hauteurs et filtrage
Pour chaque arbre, la hauteur est estimée en soustrayant l’altitude du sol (MNT) à la hauteur mesurée au sommet de l’arbre (CHM). Les arbres trop petits (ici < 5 m) sont ensuite exclus pour ne garder que les individus d’intérêt.
## 3.3.5 Préparation des données pour l’apprentissage
Pour entraîner un modèle de détection des essences d’arbre, la carte d’inventaire des arbres a été utilisée comme donnée de référence fiable. Chaque polygone visible dans les données LiDAR a été mis en correspondance avec un arbre déjà repéré manuellement grâce à une jointure spaciale. Cela a permis d’associer des caractéristiques physiques du polygone à une essence, servant de base à l’apprentissage du modèle. Seules les observations pour lesquelles l’essence (Essence) et la hauteur maximale (heightmax) étaient renseignées ont été conservées, excluant ainsi les enregistrements incomplets susceptibles de biaiser l’apprentissage supervisé. Pour limiter l’effet des classes très rares, seules les essences représentées au moins deux fois dans l’échantillon ont été retenues.
## 3.3.6 Extraction des variables explicatives
À partir des géométries des couronnes d’arbres, plusieurs variables géométriques ont été dérivées : 
* Aire (area) : surface de la couronne projetée.
* Périmètre (perimeter) : longueur du contour.
* Circularité : cette variable mesure la compacité de la forme (1 pour un cercle parfait).
* Élongation : estimée comme le rapport entre la longueur du rectangle minimum englobant et la racine carrée de l’aire.
## 3.3.7 Construction du jeu de données d’apprentissage
Un ensemble de données a été constitué avec pour variables explicatives les caractéristiques géométriques mentionnées ci-dessus, et pour variable cible l’essence. Pour valider notre modèle, les données ont été séparées en deux ensembles aléatoires : un pour l’apprentissage (80 % du jeu), un pour la validation (20 % du jeu).
## 3.3.8 Modélisation par apprentissage supervisé
L’algorithme CatBoostClassifier (Figure 5) a été utilisé pour effectuer la classification multiclasse des essences d’arbres. CatBoost est un algorithme open source de machine learning développé par Yandex. Il repose sur un boosting de gradient, c’est-à-dire qu’on segmente des variables faibles et des variables fortes en fonction de leur puissance explicative. Cela est particulièrement adapté aux jeux de données hétérogènes, et pour lesquels il n’y a pas d’explications scientifiques. Ici, il n’y a pas d’explication de causalité entre, par exemple, l’élongation d’un arbre et son essence. 

<figure align="center">
  <img src="https://github.com/user-attachments/assets/b9507c99-c8a7-4ba9-bc00-60280df1d320"
       alt="Schéma explicatif du fonctionnement de l’algorithme CatBoost utilisé pour l’apprentissage"
       width="75%">
  <figcaption><strong>Figure 5 –</strong> Schéma explicatif du fonctionnement de l’algorithme CatBoost utilisé pour l’apprentissage.</figcaption>
</figure>

## 3.3.9 Évaluation des performances
Les performances du modèle ont été évaluées sur l’ensemble de test à l’aide de l’accuracy, c’est-à-dire le nombre de prédictions correctes sur le nombre total de prédictions données.