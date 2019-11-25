#  Mise en oeuvre de RServe2
## Todo
1. Sur l'interface de création d'un nouveau plan permettre le choix du moteur:
  - Variable **engine** = 1 pour la version legacy
  - Variable **engine** = 2 pour la nouvelle version (RServe2)
  - Par défaut la vers1on 1 sera proposée, et donc l'option **engine** = 1

2. Sur l'interface de création d'un nouveau plan permettre le choix du format généré:
  - 4 formats possibles : **HTML** (par défaut), **ODT**, **PDF**, **WORD**
  - Les formats **ODT**, **PDF** et **WORD** ne sont disponibles qu'avec RServe2

3. Exécution du script R
  - Actuellement le script est exécuté par la ligne 120 du fihier StatModuleR/blob/development/src/libs/r_system/r_player.js
    - suppressWarnings(knit2html(script));
  - Cette ligne devra être remplacée suivant le format de sortie par:
    - **HTML**:
       - suppressWarnings(render(script, html_document(md_extension="-markdown_in_html_blocks"),
                   output_file = "output.html")))
    - **ODT**:
       - suppressWarnings(render(script, odt_document(),  output_file = "output.odt"))
    - **PDF**:
       - suppressWarnings(render(script, pdf_document(),  output_file = "output.pdf"))
    - **WORD**:
       - suppressWarnings(render(script, word_document(),  output_file = "output.docx"))

4. Fichiers GADM
  - Actuellement le serveur Node.js crée un lien symbolique "*GADM*" vers un répertoire ccontenant les shapefiles provenant de la version 2.8 de *GADM.org*, Les dernières versions de GADMTools utilisent la version 3.1 des shapefiles de *GADM.org*. Je préconise donc de garder le même nom pour le lien symbolique (*GADM*) mais celui-ci devra pointer vers un répertoire différent dans le cas de RServe2.
   - Créer 2 scripts shell pour importer les shapefiles au formats SP et SF
