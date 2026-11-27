# Réponses – TP Bootstrap « Fiche patient »

** ferjani, mayssa :**

## Étape 1

1. Pourquoi faut-il copier le code d'intégration depuis la documentation officielle plutôt que depuis un forum ou un ancien TP ?

   _Votre réponse : Le lien Bootstrap est une adresse sur Internet (URL). Si une seule lettre est fausse, le navigateur ne trouve pas le fichier et la page reste sans mise en forme.
   La documentation officielle donne un code déjà testé et correct. En le copiant, on évites les erreurs et on est sûr que le fichier vient de la source oficielle.

2. À quoi sert l'attribut `integrity=` ? Et `crossorigin="anonymous"` ?

   _Votre réponse : Le fichier Bootstrap est hébergé sur un serveur externe (le CDN jsDelivr). 
   1. integrity: Le hash est l'« empreinte » du vrai fichier Bootstrap.
   Le navigateur télécharge le fichier, calcule son empreinte et la compare à celle écrite dans le code.
   Si elles sont identiques, le fichier est utilisé. Si elles sont différentes, le fichier a été modifié ou corrumpu et le navigateur le refuse.
   2. crossorigin: Il demande au navigateur de Télécharge ce fichier depuis l'autre site sans envoyer d'informations personnelles (cookies, identifiants). Il est nécessaire pour que la vérification integrity fonctionne.

## Étape 3

3. Que se passe-t-il quand la fenêtre devient plus étroite que 768 px ? Quelle classe provoque ce comportement ?

   _Votre réponse : Sous 768 px, les deux cards passent l'une sous l'autre, chacune en pleine largeur. C'est la classe col-md-6 (avec col-12) qui provoque ce comportement : col-md-6 ne s'applique qu'à partir de 768 px, et en dessous c'est col-12 qui prend le relais.

## Étape 4

4. À quoi sert la classe `table-responsive` ? Comment le vérifiez-vous dans le navigateur ?

   _Votre réponse : table-responsive permet au tableau de défiler horizontalement dans son conteneur quand l'écran est trop étroit, au lieu de faire déborder toute la page.

## Étape 5

5. Pourquoi chaque `<label>` possède-t-il un attribut `for` qui correspond à l'`id` d'un champ ?

   _Votre réponse : L'attribut for relie le label à son champ de saisie : sa valeur est identique à l'id du champ concerné. Cela présente deux intérêts :

Confort d'utilisation : un clic sur le texte du label place le curseur dans le champ correspondant, ce qui élargit la zone cliquable (utile sur mobile).
Accessibilité : les lecteurs d'écran peuvent annoncer le libellé associé à chaque champ, ce qui aide les personnes malvoyantes à remplir le formulaire.

## Bilan

6. Citez deux avantages et une limite de Bootstrap par rapport à du CSS écrit à la main.

   _Votre réponse : Bootstrap permet de réaliser rapidement une interface cohérente et responsive grâce à des classes prêtes à l'emploi, sans écrire de CSS, et sa documentation est très complète. En revanche, les pages ont un aspect assez générique, et la personnalisation avancée oblige à écrire du CSS supplémentaire ; le framework charge aussi du code inutilisé.
