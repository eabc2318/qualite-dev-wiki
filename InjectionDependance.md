# Injection de dépendances

Pour l'injection de dépendances, quand une classe crée elle-même ce dont elle a besoin avec new, elle est trop collée à une implémentation précise.

Tout d’abord, on peut avoir comme dépendance un accès à une base de données, un service d’envoi de notifications ou un logger. Quand la classe fabrique elle-même ces objets avec new, changer de mécanisme oblige à modifier la classe cliente, et les tests deviennent vite compliqués parce qu’on ne peut pas facilement mettre une version de test à la place de la vraie.

L’injection de dépendances règle ça en laissant un élément extérieur donner les dépendances à l’objet au lieu qu’il les crée lui-même.

Ensuite, en Java, on fait souvent ça par le constructeur pour que les dépendances soient obligatoires dès la création de l’objet, ou par un setter si on peut les changer après, en s’appuyant de préférence sur des interfaces.

Par exemple, dans un service de commande, on passe une interface de notification par le constructeur, puis des classes à part gèrent l’envoi par mail ou par SMS, et le service appelle juste la méthode de notification reçue.

En Java, on retrouve cette logique partout dans les frameworks comme Spring, ou dès qu’on passe une interface en paramètre d’un constructeur ou d’une méthode.

Un de ses plus grands points forts est qu’on réduit le couplage, qu’on facilite les tests avec des fausses implémentations et qu’on voit tout de suite de quoi une classe a besoin. Par contre, quand le projet grossit avec plein de classes et de dépendances, assembler tout à la main peut vite devenir lourd si on n’a pas une bonne organisation ou un outil dédié.

## Exemple d'utilisation de l'injection de dépendances

**ServiceNotification.java :**
```java
public interface ServiceNotification {
  public void envoyer(String message);
}



**NotificationEmail.java :**
```java
public class NotificationEmail implements ServiceNotification {
  private String adresse;

  public NotificationEmail(String adresse) {
    this.adresse = adresse;
  }

  public void envoyer(String message) {
    System.out.println("Mail envoyé à " + adresse + " : " + message);
  }
}


