## Character controller

- Physique custom (il faut vérifier s'ils ont peut utiliser des Rigidbody en kinematique pour pouvoir conserver les trigger).
- Gestion des slopes.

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
