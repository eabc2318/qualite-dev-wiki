# Patron Stratégie (comportemental)

Dans une application orientée objet, un même traitement peut comporter plusieurs variantes selon la situation, comme le choix d'un moyen de paiement, d'un mode de livraison ou d'un algorithme de tri. Lorsque ces variantes sont regroupées dans une même classe à l'aide de structures conditionnelles, la classe devient vite difficile à lire et à faire évoluer.

Le patron Stratégie résout ce problème en extrayant chaque variante dans une classe distincte qui implémente une interface commune. Une classe contexte conserve une référence vers cette interface et lui délègue l'exécution du traitement, ce qui permet de changer de comportement à l'exécution sans modifier le contexte. Dans un système de commande, l'interface commune définit la collecte des informations et le paiement, tandis que des classes dédiées gèrent le paiement par carte bancaire ou par PayPal, la commande se contentant d'appeler la stratégie fournie.

En Java, ce patron se retrouve notamment avec l'interface Comparator utilisée pour le tri ou avec les expressions lambda lorsque le comportement tient en une seule opération. Ses principaux atouts sont la réduction des conditions répétitives, la souplesse d'évolution et la clarté de séparation des règles métier. En contrepartie, il multiplie le nombre de petites classes dans le projet et impose que le code appelant sélectionné ou fournisse la stratégie adaptée.

## Exemple d'utilisation de Stratégie

**StrategieTri.java :**
```java
import java.util.List;

public interface StrategieTri {
  public void trier(List<Integer> liste);
}
```

**TriBulle.java :**
```java
import java.util.ArrayList;
import java.util.List;

public class TriBulle implements StrategieTri {
  public TriBulle() {}
  
  public void trier(List<Integer> liste) {
    int n = liste.size();
    for (int i = 0; i < n - 1; i++) {
        boolean echange = false;
        for (int j = 0; j < n - 1 - i; j++) {
            if (liste.get(j) > liste.get(j + 1)) {
                int temp = liste.get(j);
                liste.set(j, liste.get(j + 1));
                liste.set(j + 1, temp);
                echange = true;
            }
        }
        if (!echange) break;
    }
  }
}
```

**TriSelection.java :**
```java
import java.util.ArrayList;
import java.util.List;

public class TriSelection implements StrategieTri {
  public TriSelection() {}
  
  public void trier(List<Integer> liste) {
    int n = liste.size();
    for (int i = 0; i < n - 1; i++) {
        int indiceMin = i;
        for (int j = i + 1; j < n; j++) {
            if (liste.get(j) < liste.get(indiceMin)) {
                indiceMin = j;
            }
        }
        if (indiceMin != i) {
            int temp = liste.get(i);
            liste.set(i, liste.get(indiceMin));
            liste.set(indiceMin, temp);
        }
    }
  }
}
```

**AlgoTrieTableau.java :**
```java
import java.util.ArrayList;
import java.util.List;

public class AlgoTrieTableau {
  private StrategieTri strategie;

  public AlgoTrieTableau() {}

  public void setStrategieTri(StrategieTri strategie) {
    this.strategie = strategie;
  }

  public void AlgoTrier(List<Integer> tab) {
    if (strategie !== null && tab !== null) {
      strategie.trier(tab);
    }
  }
}
```

**Main.java :**
```java
import java.util.ArrayList;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List<Integer> tab1 = new ArrayList<>(List.of(5, 9, 4, 1, 3));
    List<Integer> tab2 = new ArrayList<>(List.of(5, 9, 4, 1, 3));

    AlgoTrieTableau algo = new AlgoTrieTableau();
    algo.setStrategieTri(new TriBulle());
    algo.AlgoTrier(tab1);
    System.out.println("Tableau 1 trier par tri bulle:" + tab1);
    algo.setStrategieTri(new TriSelection());
    algo.AlgoTrier(tab2);
    System.out.println("Tableau 2 trier par tri sélection:" + tab2);
  }
}
```
