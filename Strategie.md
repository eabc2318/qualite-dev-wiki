# Patron Stratégie (comportemental)

Pour le patron Stratégie, dans une application orientée objet, un même traitement peut avoir plusieurs façons de se faire selon la situation.

Tout d’abord, on peut avoir comme choix un moyen de paiement, un mode de livraison ou un algorithme de tri. Quand toutes ces variantes sont mises dans une seule classe avec plein de if ou de switch, le code devient vite compliqué à lire et compliqué à faire évoluer.

Le patron Stratégie règle ça en mettant chaque variante dans sa propre classe, et toutes ces classes suivent la même interface. 

Ensuite, une classe contexte garde une référence vers cette interface et lui laisse faire le boulot. Comme ça, on peut changer le comportement pendant que le programme tourne, sans toucher à la classe contexte.

 Par exemple, dans un système de commande, l’interface commune prévoit la collecte des infos et le paiement, puis des classes à part gèrent la carte bancaire ou PayPal, et la commande appelle juste la stratégie qu’on lui donne.
 
En Java, on retrouve ce patron avec l’interface Comparator qui est utilisé pour le tri, ou avec les lambdas quand le traitement tient en une seule ligne.

Un des ses plus grands point forts est qu’on évite les conditions à rallonge, ce qui est souple pour ajouter des nouveautés et que les règles métier sont bien séparées. Par contre, cela fait apparaître pas mal de petites classes dans le projet, et il faut que le code qui appelle choisisse ou fournisse la bonne stratégie.


## Diagramme de classes

```mermaid
classDiagram
    AlgoTrieTableau --> StrategieTri
    StrategieTri <|-- TriBulle
    StrategieTri <|-- TriSelection

    class AlgoTrieTableau {
        strategie
        setStrategieTri()
        AlgoTrier()
    }
    class StrategieTri {
        trier()
    }
    class TriBulle {
        trier()
    }
    class TriSelection {
        trier()
    }
```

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
import java.util.List;

public class AlgoTrieTableau {
  private StrategieTri strategie;

  public AlgoTrieTableau() {}

  public void setStrategieTri(StrategieTri strategie) {
    this.strategie = strategie;
  }

  public void AlgoTrier(List<Integer> tab) {
    if (strategie != null && tab != null) {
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
    System.out.println("Tableau 2 trié par tri sélection:" + tab2);
  }
}
```

## Sources

- Gamma, Helm, Johnson, Vlissides, *Design Patterns : Catalogue des modèles de conception réutilisables*.
- Eric et Elisabeth Freeman, *Design Patterns, tête la première*.
- Refactoring.Guru — exemple d'implémentation du patron Stratégie en Java.
