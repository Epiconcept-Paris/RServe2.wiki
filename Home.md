#  Mise en oeuvre de RServe2
## Todo
1. Sur l'interface de création d'un nouveau plan permettre le choix du moteur:
  - Variable **engine** = 1 pour la version legacy
  - Variable **engine** = 2 pour la nouvelle version (RServe2)
  - Par défaut la vers1on 1 sera proposée, et ddonc l'option **engine** = 1
2. Sur l'interface de création d'un nouveau plan permettre le choix du format généré:
  - 3 formats possibles : html (par défaut), PDF, WORD
  - Les formats PDF et WORD ne sont disponibles qu'avec RServe2
3. Fichiers GADM
  - Actuellement le serveur Node.js crée un lien symbolique "*GADM*" vers un répertoire ccontenant les shapefiles provenant de la version 2.8 de *GADM.org*, Les dernières versions de GADMTools utilisent la version 3.1 des shapefiles de *GADM.org*. Je préconise donc de garder le même nom pour le lien symbolique (*GADM*) mais celui-ci devra pointer vers un répertoire différent dans le cas de RServe2.
   - Créer 2 scripts shell pour importer les shapefiles au formats SP et SF
