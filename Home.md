# **SNAKE WIKI**

## _Pour utiliser GIT_

1. Depuis votre ordinateur sur Linux, lancez la commande `sudo apt-get install git-core`, entrez votre mot de passe et laissez tourner

2. Une fois git installé, créez un dossier dans lequel vous aurez le code du projet

3. Lancez la commande `git clone https://github.com/Obiwan1995/IPI2---Snake`, ce qui aura pour effet de ramener le code de Github sur votre ordinateur

4. Puis lancez la commande `git config --global user.email "votre_mail@example.com"` en mettant l'email avec lequel vous vous êtes inscrit sur Github (cela permet de vous identifier)


### Une fois que cela est fait, vous avez plusieurs commandes de base:

- `git pull` pour mettre à jour votre dossier en fonction du code des autres
- `git add <fichier>` pour ajouter un nouveau fichier au répertoire Github
- `git rm <fichier>` pour supprimer un fichier du répertoire (ne faites pas 'clic droit' , 'supprimer' !)
- `git mv <fichier à renommer> <nouveau nom>` pour renommer un fichier (ne faites pas 'clic droit', 'renommer' !)
- `git commit -am "Commit message"` pour valider les changements effectués (Mettez TOUT LE TEMPS un message svp)
- `git commit -a` affiche une fenêtre si vous voulez mettre un commentaire plus long
- `git push` pour envoyer vos fichiers sur Github (vous devez entrer votre nom d'utilisateur et votre mot de passe à chaque fois)

**Faites des commits uniquement lorsque votre code fonctionne, il n'est pas nécessaire d'en faire tout le temps**  
**Il faut faire un commit ET un push pour que vos modifications soient prises en compte et puissent apparaître chez tout le monde**

