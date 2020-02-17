## Character controller

- Physique custom (il faut vérifier s'ils ont peut utiliser des Rigidbody en kinematique pour pouvoir conserver les trigger).
- Gestion des slopes.

## GameManager.cs

Le _GameManager_ est un singleton static qui stock et gère les données communes à toutes les scène du jeu. Ses principales fonctions sont décrites si dessous.

On l’accéde avec l'attribut static `GameManager.Instance` suivi de la fonction que l'on souhaite appeler.

### Stockage des niveaux du jeu

Au lancement du jeu tous les fichiers de sauvegardes sont chargés et stockés dans le GameManager.

```cs
private Save[] saves = new Save[3]; //store all saves of the game
```

C'est notamment le _GameManager_ qui stock les infos sur le niveaux du jeu. On y accède avec : `GameManager.Instance.GetChapters();`.

### Sauvegarde du jeu

Le _GameManager_ gère la sauvegarde du jeu. Elle se fait en lisant et écrivant dans un fichier json. Les méthodes ci dessous servent à manipuler le fichier de sauvegarde .

Pour lire le fichier de sauvegarde et stocker les infos en mémoire du GameManager.
```cs
    /// <summary>
    /// Read the SaveFile and store levels data in memory (GameManager.chapters)
    /// </summary>
    private void LoadSaveFile()
    {
    ...
    }
```


Pour sauvegarder le jeu (écrire sur le fichier de sauvegarde avec les nouvelles données)
```cs
    /// <summary>
    /// Write the SaveFile based on the new data in GameManager.Chapters
    /// </summary>
    private void WriteSaveFile()
    {
    ...
    }
```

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


