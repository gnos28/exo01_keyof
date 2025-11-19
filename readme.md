# 🏋️ Exercice "keyof" (TP)

### Objectif : Sécuriser l'accès aux propriétés.

### Instructions :

Créez un fichier `keyof.ts`.

Définissez un type `Voiture` qui est un objet contenant les propriétés suivantes : `marque` (string), `annee` (number), `estElectrique` (boolean).

Créez un type `PropsVoiture` en utilisant `keyof Voiture`.

Créez une variable `maCle` de type `PropsVoiture`.

Essayez de lui assigner `"marque"` (OK) et `"couleur"` (Erreur).