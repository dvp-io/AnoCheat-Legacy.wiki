OverDash est un script autonome qui utilise l'[API page visibility](https://developer.mozilla.org/en-US/docs/Web/Guide/User_experience/Using_the_Page_Visibility_API) du navigateur. Si votre navigateur est suffisamment récent ce script fonctionnera parfaitement.

Overdash ajoute un séparateur entre le contenu lu et le nouveau contenu quand vous changez de conversation et/ou d'onglet de navigateur.

![](http://media.dvp.io/anocheat/preview/overdash.png)

### Configuration
Pour le moment la configuration est éditable depuis le script, un panneau de configuration et le support du Cloud I/O seront prochainement implémentés.

```Javascript
config = {
  borderStyle: "dashed",
  fontSize: 7,
  borderColor: "#0074cd",
  autoScroll: 1
};
```
- [borderStyle](https://developer.mozilla.org/fr/docs/Web/CSS/border-style#Valeurs)
- [fontSize](https://developer.mozilla.org/fr/docs/Web/CSS/font-size#Valeurs)
- [borderColor](https://developer.mozilla.org/fr/docs/Web/CSS/border-color#Valeurs)
- autoScroll: _Pas encore implémenté_

### Liens
- [Installer](http://dl.dvp.io/anocheat/OverDash.user.js)
- [Voir le code](https://github.com/Antoine-Pous/AnoCheat/blob/master/OverDash.user.js)