# JavaLog

Une petite librairie de log pour Java, qui reprend l'idée des `Log.d`, `Log.e` et `Log.i` d'Android.

Quand on débogue à coups de `System.out.println`, on finit vite par ne plus s'y retrouver dans la console. Ici, chaque message s'affiche avec sa couleur, la date et l'heure, son niveau et un tag. Le tout tient en deux classes, sans dépendance.

## À quoi ça ressemble

```java
import Log.Log;

Log.d("Demo", "Valeur de x : 42");
Log.i("Demo", "Application lancée");
Log.e("Demo", "Fichier introuvable");
```

Ce qui donne dans la console, avec les couleurs en plus :

```text
2026-12-25T15:53:11.479793300 - [N.DEBUG] Demo : Valeur de x : 42
2026-12-25T15:53:11.484841500 - [N.INFO] Demo : Application lancée
2026-12-25T15:53:11.484841500 - [N.ERROR] Demo : Fichier introuvable
```

## Installation

Il faut un JDK 11 ou plus récent. Commencez par récupérer le projet :

```bash
git clone https://github.com/adrien-figueres/JavaLog.git
cd JavaLog
```

Le plus simple est ensuite de copier le dossier `src/Log` dans les sources de votre projet.

Si vous préférez passer par un `.jar`, ces deux commandes le créent dans `out/`. Il reste à l'ajouter au classpath de votre projet :

```bash
javac -encoding UTF-8 -d out/lib src/Log/*.java
jar --create --file out/javalog.jar -C out/lib .
```

## Utilisation

### Écrire un message

| Méthode | Niveau | Couleur |
| --- | --- | --- |
| `Log.d(tag, message)` | Debug | Cyan |
| `Log.i(tag, message)` | Information | Jaune |
| `Log.e(tag, message)` | Erreur | Rouge |

Le tag sert à savoir d'où vient le message, comme sous Android. En général, on y met le nom de la classe.

### Suivre ses objets

On peut aussi garder une trace des objets créés pendant l'exécution et les afficher tous en une fois. Pour ça, la classe doit hériter de `Log` et appeler `memObject(this)` dans son constructeur :

```java
import Log.Log;

public class Voiture extends Log {
    private final String modele;

    public Voiture(String modele) {
        this.modele = modele;
        memObject(this);
    }

    @Override
    public String toString() {
        return "Voiture{modele='" + modele + "'}";
    }
}
```

Ensuite, `printAllObjectInMemory()` affiche tout ce qui a été enregistré :

```java
new Voiture("Clio");
new Voiture("208");

Log.printAllObjectInMemory();
```

```text
2026-12-25T15:53:11.486845300 - [N.OBJECT] OBJECT_DETAILS : Voiture{modele='Clio'}
2026-12-25T15:53:11.486845300 - [N.OBJECT] OBJECT_DETAILS : Voiture{modele='208'}
```

L'affichage passe par `toString()`. Si vous ne la redéfinissez pas, vous verrez quelque chose comme `Voiture@75b84c92`, ce qui n'aide pas beaucoup.

## Essayer la démo

Le projet s'ouvre directement dans IntelliJ IDEA, où il suffit de lancer `Main`. Depuis un terminal :

```bash
javac -encoding UTF-8 -d out/demo -sourcepath src src/Main.java
java -cp out/demo Main
```

## Bon à savoir

Les objets passés à `memObject` restent en mémoire jusqu'à la fin du programme, donc mieux vaut s'en servir uniquement pour déboguer.

Si des caractères bizarres comme `[0;36m` apparaissent à la place des couleurs, c'est que votre console ne gère pas les codes ANSI.

## Structure du projet

```text
src/
├── Log/
│   ├── Log.java        # Les méthodes de log
│   └── LogColor.java   # Les codes couleur ANSI
├── Test/
│   └── Vehicule.java   # Exemple d'objet suivi
└── Main.java           # La démo
```

## Contribuer

Si vous trouvez un bug ou si vous avez une idée, vous pouvez ouvrir une [issue](https://github.com/adrien-figueres/JavaLog/issues) ou envoyer une pull request.
