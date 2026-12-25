# 🪵 JavaLog

Une petite librairie de log pour Java, inspirée des `Log.d` / `Log.e` / `Log.i` d'Android.

Vos `System.out.println` se perdent dans la console ? JavaLog leur ajoute une couleur, la date et l'heure, un niveau et un tag. Deux classes, aucune dépendance.

## 👀 Aperçu

```java
import Log.Log;

Log.d("Demo", "Valeur de x : 42");
Log.i("Demo", "Application lancée");
Log.e("Demo", "Fichier introuvable");
```

Dans la console (les couleurs en plus) :

```text
2026-12-25T15:53:11.479793300 - [N.DEBUG] Demo : Valeur de x : 42
2026-12-25T15:53:11.484841500 - [N.INFO] Demo : Application lancée
2026-12-25T15:53:11.484841500 - [N.ERROR] Demo : Fichier introuvable
```

## 🚀 Installation

Il vous faut un JDK 11 ou plus récent.

Récupérez le projet :

```bash
git clone https://github.com/adrien-figueres/JavaLog.git
cd JavaLog
```

Copiez ensuite le dossier `src/Log` dans les sources de votre projet, et c'est prêt.

Vous préférez un `.jar` ? Générez-le, puis ajoutez-le au classpath de votre projet :

```bash
javac -encoding UTF-8 -d out/lib src/Log/*.java
jar --create --file out/javalog.jar -C out/lib .
```

## 📖 Utilisation

### Écrire un message

| Méthode | Niveau | Couleur |
| --- | --- | --- |
| `Log.d(tag, message)` | Debug | Cyan |
| `Log.i(tag, message)` | Information | Jaune |
| `Log.e(tag, message)` | Erreur | Rouge |

Comme sous Android, le premier paramètre est un tag qui indique d'où vient le message.

### Suivre ses objets

JavaLog peut aussi garder une trace des objets que vous créez, pour tous les afficher d'un coup. Il suffit d'hériter de `Log` et d'appeler `memObject(this)` dans le constructeur :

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

Puis, n'importe où dans votre code :

```java
new Voiture("Clio");
new Voiture("208");

Log.printAllObjectInMemory();
```

```text
2026-12-25T15:53:11.486845300 - [N.OBJECT] OBJECT_DETAILS : Voiture{modele='Clio'}
2026-12-25T15:53:11.486845300 - [N.OBJECT] OBJECT_DETAILS : Voiture{modele='208'}
```

💡 Pensez à redéfinir `toString()`, sinon vous obtiendrez quelque chose comme `Voiture@75b84c92`.

## 🎮 Essayer la démo

Ouvrez le projet dans IntelliJ IDEA et lancez `Main`, ou passez par le terminal :

```bash
javac -encoding UTF-8 -d out/demo -sourcepath src src/Main.java
java -cp out/demo Main
```

## ⚠️ Bon à savoir

- Les objets passés à `memObject` restent en mémoire jusqu'à la fin du programme. À réserver au débogage.
- Les couleurs nécessitent une console compatible avec les codes ANSI.

## 🗂️ Structure du projet

```text
src/
├── Log/
│   ├── Log.java        # Les méthodes de log
│   └── LogColor.java   # Les codes couleur ANSI
├── Test/
│   └── Vehicule.java   # Exemple d'objet suivi
└── Main.java           # La démo
```

## 🤝 Contribuer

Une idée, un bug ? Ouvrez une [issue](https://github.com/adrien-figueres/JavaLog/issues) ou proposez une pull request !
