Le _GameManager_ est un singleton static qui stock et gère les données communes à toutes les scène du jeu. C'est l'objet qui fait le lien entre tous les autres. La plupart des script stock des données et / ou appelles des fonctions du _GameManager_ afin de communiquer avec un autre script. Ses principales fonctions sont décrites si dessous.

On l’accède avec l'attribut static `GameManager.Instance` suivi de la fonction que l'on souhaite appeler.

## Stockages des sauvegardes

Au lancement du jeu tous les fichiers de sauvegardes sont chargés et stockés dans le GameManager dans un tableau.

```cs
private Save[] saves = new Save[3]; //store all saves of the game
```

Il est ensuite facile d'accéder à ces données avec les attributs

```cs
    private int currentSave = -1; //l'indice de la save courante
    private int currentChapter = -1; //l'indice du chapitre courant
```

Le _GameManager_ propose plusieurs fonctions afin d'accéder aux données qu'il contient.

```cs
    public List<Chapter> GetChapters(){...} //renvoie une List<Chapter> de la currentSave
```

## Chargement de scènes

Le _GameManager_ propose une fonction qui permet de charger une scène de façon asynchrone en faisant apparaître un écran de chargement.

```cs
    public void LoadScene(string sceneName){...}
```

### Cas particuliers

Il existe des chargements de scène qui nécessitent des traitement particuliers. C'est cas particulier sont:


#### Chargement du Menu principal :

La scène du menu principal rassemble plusieurs canvas que l'on affiche ou non, en fonction de là où le joueur se trouve dans le menu. Ainsi, il est nécessaire quand on charge le menu, de savoir quel est le canvas que l'on souhaite charger, afin de se rendre des différents endroits du menu. Pour cela il faut fournir les informations via l'objet `LoadingMenuInfo` à la fonction `LoadMenu()`.

```cs
    public void LoadMenu(string sceneName, LoadingMenuInfo loadingInfo)
```

```cs
public class LoadingMenuInfo
{
    private int startingMenuScene; // Menu to open when going in the mainMenu scene (mainMenu, SaveFile, chapterSelection)
...
}
```
Les indices des différentes scènes étant :

|    Indice     |     Scène     |
| :------------: | :-------------: |
|       0       | Menu Principal  |
|       1       | Menu Saves     |
|       2       | Menu Chapters  |

On peut ensuite en appelant `GameManager.Insance.LoadMenu(string sceneName, LoadingMenuInfo loadingInfo)`.


#### Chargement d'un chapitre :

Par défaut, le chargement d'un chapitre nous emmène automatiquement au premier tableau du chapitre. Cependant, on veut pouvoir choisir dans quel tableau le joueur est placé quand il lance le chapitre. Ce qui lui permet, depuis le menu du choix des niveaux, de choisir n'importe quel niveau paris ceux débloqués. Il faut alors utiliser la fonction `LoadChapter()` en lui précisant les bonnes `LoadingChapterInfo`.

```cs
   public void LoadChapter(string sceneName, LoadingChapterInfo loadingInfo)
```

```cs
public class LoadingChapterInfo
{
    private int startLevelIndex;
...
}
```
L'indice `startLevelIndex` étant l'indice du tableau auquel on souhaiterait commencer.

On peut ensuite en appelant `GameManager.Insance.LoadChapter(string sceneName, LoadingChapterInfo loadChapterInfo)`.

## Mode debug

Le _GameManager_ permet d'afficher un canvas affichant toutes les informations nécessaires au debug du jeu, en appuyant sur la combinaison de touches "altgr + D"