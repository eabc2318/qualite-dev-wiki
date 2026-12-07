# Injection de dépendances

Pour l'injection de dépendances, quand une classe crée elle-même ce dont elle a besoin avec new, elle est trop collée à une implémentation précise.

Tout d’abord, on peut avoir comme dépendance un accès à une base de données, un service d’envoi de notifications ou un logger. Quand la classe fabrique elle-même ces objets avec new, changer de mécanisme oblige à modifier la classe cliente, et les tests deviennent vite compliqués parce qu’on ne peut pas facilement mettre une version de test à la place de la vraie.

L’injection de dépendances règle ça en laissant un élément extérieur donner les dépendances à l’objet au lieu qu’il les crée lui-même.

Ensuite, en Java, on fait souvent ça par le constructeur pour que les dépendances soient obligatoires dès la création de l’objet, ou par un setter si on peut les changer après, en s’appuyant de préférence sur des interfaces.

Par exemple, dans un service de commande, on passe une interface de notification par le constructeur, puis des classes à part gèrent l’envoi par mail ou par SMS, et le service appelle juste la méthode de notification reçue.

En Java, on retrouve cette logique partout dans les frameworks comme Spring, ou dès qu’on passe une interface en paramètre d’un constructeur ou d’une méthode.

Un de ses plus grands points forts est qu’on réduit le couplage, qu’on facilite les tests avec des fausses implémentations et qu’on voit tout de suite de quoi une classe a besoin. Par contre, quand le projet grossit avec plein de classes et de dépendances, assembler tout à la main peut vite devenir lourd si on n’a pas une bonne organisation ou un outil dédié.

## Diagramme de classes

```mermaid
classDiagram
    ServiceCommande --> ServiceNotification
    ServiceNotification <|-- NotificationEmail
    ServiceNotification <|-- NotificationSms
    ServiceNotification <|-- NotificationTest

    class ServiceCommande {
        serviceNotification
        validerCommande()
    }
    class ServiceNotification {
        envoyer()
    }
    class NotificationEmail {
        envoyer()
    }
    class NotificationSms {
        envoyer()
    }
    class NotificationTest {
        envoyer()
    }
```

## Exemple d'utilisation de l'injection de dépendances

**ServiceNotification.java :**
```java
public interface ServiceNotification {
  public void envoyer(String message);
}
```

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
```


**NotificationSms.java :**
```java
public class NotificationSms implements ServiceNotification {
  private String numero;

  public NotificationSms(String numero) {
    this.numero = numero;
  }

  public void envoyer(String message) {
    System.out.println("SMS envoyé au " + numero + " : " + message);
  }
}
```


**NotificationTest.java :**
```java
public class NotificationTest implements ServiceNotification {
  public String dernierMessage;

  public NotificationTest() {}

  public void envoyer(String message) {
    this.dernierMessage = message;
    System.out.println("[TEST] Notification simulée : " + message);
  }
}
```


**ServiceCommande.java :**
```java
public class ServiceCommande {
  private ServiceNotification serviceNotification;

  public ServiceCommande(ServiceNotification serviceNotification) {
    this.serviceNotification = serviceNotification;
  }

  public void validerCommande(String reference) {
    if (serviceNotification != null && reference != null) {
      System.out.println("Commande " + reference + " validée.");
      serviceNotification.envoyer("Commande " + reference + " confirmée.");
    }
  }
}
```


**ServiceCommande.java :**
```java
public class Main {
  public static void main(String[] args) {
    ServiceCommande commandeMail = new ServiceCommande(new NotificationEmail("Lycanthropes@exemple.fr"));
    commandeMail.validerCommande("CMD-01");

    ServiceCommande commandeSms = new ServiceCommande(new NotificationSms("0667676767"));
    commandeSms.validerCommande("CMD-02");

    NotificationTest notifTest = new NotificationTest();
    ServiceCommande commandeTest = new ServiceCommande(notifTest);
    commandeTest.validerCommande("CMD-03");
    System.out.println("Dernier message enregistré : " + notifTest.dernierMessage);
  }
}
```

## Sources

- Gamma, Helm, Johnson, Vlissides, *Design Patterns : Catalogue des modèles de conception réutilisables*.
- Eric et Elisabeth Freeman, *Design Patterns, tête la première*.
- Joydip Kanjilal, article sur l'injection de dépendances et l'inversion de contrôle sur CodeGuru.
