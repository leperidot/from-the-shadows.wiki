## Character controller

- Physique custom (il faut vérifier s'ils ont peut utiliser des Rigidbody en kinematique pour pouvoir conserver les trigger).
- Gestion des slopes.

## GameManager.cs

Le _GameManager_ est un singleton static qui stock et gère les données communes à toutes les scène du jeu. C'est l'objet qui fait le lien entre tous les autres. La plupart des script stock des données et / ou appelles des fonctions du _GameManager_ afin de communiquer avec un autre script. Ses principales fonctions sont décrites si dessous.

On l’accède avec l'attribut static `GameManager.Instance` suivi de la fonction que l'on souhaite appeler.

### Stockages des sauvegardes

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

### Chargement de scènes

Le _GameManager_ propose une fonction qui permet de charger une scène de façon asynchrone en faisant apparaître un écran de chargement.

```cs
    public void LoadScene(string sceneName){...}
```

#### Cas particuliers

Il existe des chargements de scène qui nécessitent des traitement particuliers. C'est cas particulier sont:


- Chargement du Menu principal :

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


- Chargement d'un chapitre :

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


### SaveManager.cs

De la même manière que le _GameManager_ le _SaveManager_ est un singleton static mais lui, permet de gérer la lecture et l'écriture des fichiers de sauvegarde. Pour cela il implémente les fonctions ci dessous :

#### Lecture : On entend par Lecture du fichier de sauvegarde, le fait d'aller lire le fichier _.json_ contenant les informations de la sauvegarde, afin de construire nos données et de les stocker dans le _GameManager_.

```cs
    public void LoadSaveFile(int save)
    {
        StartCoroutine(LoadSaveFileAsync(save));
    }

    static IEnumerator LoadSaveFileAsync(int saveIndex)
    {
        bool finished = false;

        while (!finished)
        {
            GameManager.Instance.Loading = true;

            string json = File.ReadAllText(Application.persistentDataPath + "/Saves/SaveFile" + saveIndex + ".json");

            Save createdSave = JsonUtility.FromJson<Save>(json);
            FileInfo fileInfo = new FileInfo(Application.persistentDataPath + "/Saves/SaveFile" + saveIndex + ".json");
            createdSave.LastOpenDate = new SerializableDate(fileInfo.LastWriteTime);
            GameManager.Instance.Saves[saveIndex] = createdSave;
            Debug.Log("Save " + saveIndex + " loaded : " + createdSave.Print());

            finished = true;
        }
        yield return null;
        GameManager.Instance.Loading = false;
    }
```

#### Écriture : On entend par écriture, le fait de récupérer les données du _GameManager_, de les serialiser et de les écrire sur le fichier de sauvegarde.

```cs
    public void WriteSaveFile()
    {
        StartCoroutine(WriteSaveFileAsync());
    }

private IEnumerator WriteSaveFileAsync()
    {
        bool finished = false;

        if (GameManager.Instance.CurrentSave != -1)
        {
            while (!finished)
            {
                int currentSave = GameManager.Instance.CurrentSave;

                StreamWriter stream = new StreamWriter(Application.persistentDataPath + "/Saves/SaveFile" + GameManager.Instance.CurrentSave + ".json");
                //string jsonString = JsonConvert.SerializeObject(GameManager.Instance.Saves[currentSave]);
                string jsonString = JsonUtility.ToJson(GameManager.Instance.Saves[currentSave], true);
                stream.Write(jsonString);
                stream.Close();

                finished = true;
                yield return null;
            }
        }
        else
        {
            Debug.LogWarning("WARN : SaveManager.WriteSaveFile: GameManager.CurrentSave is not set. Not saving.");
        }
```

#### Création de nouveaux fichier de sauvegarde :

#### Surpression d'un fichier de sauvegarde :

### Mode debug

Le _GameManager_ possède un attribut booléen "debuging". Appuyer sur F3 permet d'activer ou non le mode debug. On peut ensuite savoir sur le GameManager est en mode debug ou non avec _GameManager.Instance.Debuging_

## Class Chapter

La classe _Chapter_ stock toutes les informations concernant un chapitre dans le jeu. Un chapitre est composé de plusieurs niveaux.
```cs
public class Chapter
{
    public string chapterName;
    private List<Level> levels;
    ...
}
```

## Class Level

La classe _Level_ stock toutes les informations à propos d'un tableau du jeu. 
```cs
public class Level
{
    public string levelName;
    public bool completed = false; //indicates wether the level as been completed or not
    public int nbCollectibleTaken; //The number of collectible the player took
    public int totalNbCollectible; //The total number of collectible there are in the level
    private Transform spawnPoint; //Position where the player should start the level
    private Transform cameraPoint; //position where the camera should look
    ...
}
```

## Points à approfondir

### Collisions dynamique

Plusieurs approches : 
- **Utiliser un mesh collider pour la collision. Il faut vérifier s'il le mesh collider s'update au runtime si le mesh est modifié**.
- Voxeliser la colision, découper la plateforme en plusieurs petit box collider (peu probable).



***
