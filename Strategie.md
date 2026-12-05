## Patron Stratégie (comportemental)

Dans une application orientée objet, un même traitement peut comporter plusieurs variantes selon la situation, comme le choix d'un moyen de paiement, d'un mode de livraison ou d'un algorithme de tri. Lorsque ces variantes sont regroupées dans une même classe à l'aide de structures conditionnelles, la classe devient vite difficile à lire et à faire évoluer.

Le patron Stratégie résout ce problème en extrayant chaque variante dans une classe distincte qui implémente une interface commune. Une classe contexte conserve une référence vers cette interface et lui délègue l'exécution du traitement, ce qui permet de changer de comportement à l'exécution sans modifier le contexte. Dans un système de commande, l'interface commune définit la collecte des informations et le paiement, tandis que des classes dédiées gèrent le paiement par carte bancaire ou par PayPal, la commande se contentant d'appeler la stratégie fournie.

En Java, ce patron se retrouve notamment avec l'interface Comparator utilisée pour le tri ou avec les expressions lambda lorsque le comportement tient en une seule opération. Ses principaux atouts sont la réduction des conditions répétitives, la souplesse d'évolution et la clarté de séparation des règles métier. En contrepartie, il multiplie le nombre de petites classes dans le projet et impose que le code appelant sélectionné ou fournisse la stratégie adaptée.

StrategieTri.java :
```java
import java.util.List;

public interface StrategieTri {
  public void trier(List<int> tab);
}
```

TriBulle.java :
```java
import java.util.ArrayList;
import java.util.List;

public class TriBulle implements StrategieTri {
  public void trier(List<int> tab) {
    
  }
}
```

AlgoTrieTableau.java :
```java
import java.util.ArrayList;
import java.util.List;

public class AlgoTrieTableau {
  private StrategieTri strategie;

  public AlgoTrieTableau() {}

  public void setStrategieTri(StrategieTri strategie) {
    this.strategie = strategie;
  }

  public void AlgoTrier(List<int> tab) {
    if (strategie !== null && tab !== null) {
      strategie.trier(tab);
    }
  }
}
```

Main.java :
```java
import java.util.ArrayList;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List<int> tab1 = new ArrayList<>(List.of(5, 9, 4, 1, 3));
    List<int> tab2 = new ArrayList<>(List.of(5, 9, 4, 1, 3));

    AlgoTrieTableau algo = new AlgoTrieTableau();
  }
}
```
