#Pour pouvoir lancer les tests unitaires#
#Ne fonctionne pas encore, ne lancez pas ces commandes#

Nous avons une libraire appelée cmocka qui nous permet de lancer des tests unitaires sur des fichiers C. La librairie affiche si les tests sont passés ou non et affiche une erreur si le test a produit une erreur.

##Pour installer la librairie##
1. Lancer la commande `sudo apt-get install libcmocka-dev`
2. Lancer la commande `echo 'export LD_LIBRARY_PATH=/usr/local/lib:${LD_LIBRARY_PATH}' >> ~/.bashrc`


##Pour lancer le test##
1. Aller dans le dossier cmocka-1.0.1 puis dans le dossier tests
2. Lancer "gcc test_basics.c -o test \`pkg-config --libs cmocka\`"
3. Enfin, lancer `./test` et le test devrait se dérouler correctement
