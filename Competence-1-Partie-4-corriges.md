# Compétence 1 - Partie 4 : corrigés

## Lab 5 : la fiche decouverte-cloud.md

- **GitHub Pages** : PaaS. Tu fournis tes fichiers, la plateforme gère les serveurs, le réseau et HTTPS.
- **SaaS utilisé** : toute application en ligne prête à l'emploi (Gmail, Canva, Microsoft 365, WhatsApp Web...).
- **IaaS trouvé en ligne** : une machine virtuelle à louer (AWS EC2, machine virtuelle Azure, instance OVHcloud ou Scaleway...).

Problèmes fréquents :

| Problème | Solution |
|---|---|
| Erreur 404 sur le site | Vérifier que le fichier s'appelle exactement `index.html`, à la racine du dépôt, puis attendre quelques minutes |
| Le menu Pages ne propose pas la publication | Vérifier que le dépôt est public |
| L'ancienne version s'affiche | Recharger avec Ctrl + F5 |

## Exercice 12 : IaaS, PaaS ou SaaS ?

| Service | Réponse | Pourquoi |
|---|---|---|
| A. Messagerie dans le navigateur | SaaS | Le logiciel est prêt, il suffit de l'utiliser |
| B. Machine virtuelle louée à l'heure | IaaS | On loue une machine et on gère le système |
| C. Plateforme qui lance le code | PaaS | On envoie le code, la plateforme gère les serveurs |
| D. Outil en ligne pour créer des affiches | SaaS | Le logiciel est prêt, il suffit de l'utiliser |
| E. Serveur vide pour installer une base | IaaS | On installe et on maintient tout soi-même |
| F. Service qui publie un site à partir de tes fichiers | PaaS | On fournit les fichiers, la plateforme les publie |

## Mini-projets : grille de relecture

**Mini-projet 1**
- Les 5 étapes sont présentes et dans l'ordre : DNS, TCP, TLS, HTTP, affichage.
- L'exemple est réel : site, code de statut et 2 en-têtes observés.
- Le rôle du serveur est résumé en une phrase.
- Un schéma est présent, et la fiche tient en 2 pages.

**Mini-projet 2**
- Les étapes sont numérotées et les commandes expliquées.
- Le guide a été testé en repartant de zéro.
- 2 choix personnels sont justifiés.
- Aucun mot de passe ni aucune clé n'apparaît.

## Étude de cas : éléments de réponse

1. **Principe touché : la confidentialité.** Des données personnelles ont été copiées par un inconnu. Rien n'indique que les données ont été modifiées ou que le service s'est arrêté.

2. **Causes et 3. solutions**

| Erreur | Mesure |
|---|---|
| Base accessible depuis Internet | Accès privé par défaut, limité au réseau de l'entreprise |
| Aucun mot de passe sur la base | Authentification obligatoire |
| Vraies données clients utilisées pour un test | Données fictives ou anonymisées |
| Base oubliée après le test | Supprimer les ressources de test, avec une date de fin |
| Aucune surveillance des accès | Journaux d'accès et alertes |

Deux erreurs et deux mesures suffisent pour valider.

4. **Gravité.** Les mots de passe en clair sont utilisables immédiatement. Beaucoup de clients réutilisent le même mot de passe : l'attaquant peut donc essayer ces identifiants sur leur boîte mail, leurs réseaux sociaux ou d'autres boutiques. Avec un hachage adapté aux mots de passe, les retrouver aurait été beaucoup plus long et difficile.
