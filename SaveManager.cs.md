De la même manière que le _GameManager_ le _SaveManager_ est un singleton static mais lui, permet de gérer tout ce qui touche aux fichiers de sauvegarde.

De façon à ce que les fichiers de sauvegarde, soient persistants, locaux et non altérés par le build du jeu, sont stockés dans le chemin donné par la fonction `Application.persistentDataPath` qui de base renvoie _"C:\Users\\*nomUtilisateur*\AppData"_ 

### Création de nouveaux fichier de sauvegarde :

```cs
    public void CreateSaveFile(int save, int nbPlayer)
    {
        //création du file
        StreamWriter streamWriter = File.CreateText(Application.persistentDataPath + "/Saves/SaveFile" + save + ".json");

        //création des dictionnaires de metadonnées
        StringIntDictionary mInt = new StringIntDictionary();
        mInt.Add("jumpNumber1", 0);
        mInt.Add("jumpNumber2", 0);
        mInt.Add("playerDeath1", 0);
        mInt.Add("playerDeath2", 0);

        StringFloatDictionary mFloat = new StringFloatDictionary();
        mFloat.Add("distance1", 0);
        mFloat.Add("distance2", 0);
        mFloat.Add("totalTimePlayed", 0);

        //On créer les chapitres et les tableaux, puis on l'écrit sur le nouveau fichier.
        List<Level> lvlChap0 = new List<Level>();
        lvlChap0.Add(new Level(false, new bool[] { false }));
        lvlChap0.Add(new Level(false, new bool[] { false }));
        lvlChap0.Add(new Level(false, new bool[] { false }));

        List<Level> lvlChap1 = new List<Level>();
        lvlChap1.Add(new Level(false, new bool[] { false }));

        List<Chapter> chapters = new List<Chapter>();
        chapters.Add(new Chapter(lvlChap0));
        chapters.Add(new Chapter(lvlChap1));
        chapters.Add(new Chapter(lvlChap1));
        chapters.Add(new Chapter(lvlChap1));
        chapters.Add(new Chapter(lvlChap1));

        //enfin, on créer la save qui contient toutes les informations
        Save createdSave = new Save(chapters, nbPlayer, mInt, mFloat, new SerializableDate(DateTime.Now));


        string saveFileContent = JsonUtility.ToJson(createdSave, true);

        //On rempli le nouveau SaveFile
        streamWriter.Write(saveFileContent);
        streamWriter.Close();

        LoadSaveFile(save);
    }
```
### Surpression d'un fichier de sauvegarde :

On supprime simplement le fichier _.json_ dans l'exploration de fichier.

```cs
    public void DeleteSaveFile(int save)
    {
        File.Delete(Application.persistentDataPath + "/Saves/SaveFile" + save + ".json");
        GameManager.Instance.Saves[save] = null;
    }
```
### Lecture : 

On entend par Lecture du fichier de sauvegarde, le fait d'aller lire le fichier _.json_ contenant les informations de la sauvegarde, afin de construire nos données et de les stocker dans le _GameManager_.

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

Nous avons fait le choix de lire et de stocker tous les fichiers de sauvegarde au lancement du jeu, de façon à ne pas avoir à les load at run time. Pour cela on utilise la fonction `LoadAllSaveFiles()`.

```cs
    public void LoadAllSaveFiles()
    {
        StartCoroutine(LoadAllsaveFilesAsync());
    }

    /// <summary>
    /// Asynchromously loads all the saves
    /// </summary>
    /// <returns></returns>
    private IEnumerator LoadAllsaveFilesAsync()
    {
        GameManager.Instance.Loading = true;
        bool finished = false;

        while (!finished)
        {
            if (!Directory.Exists(Application.persistentDataPath + "/Saves"))
            {
                Directory.CreateDirectory(Application.persistentDataPath + "/Saves");
            }
            DirectoryInfo directoryInfo = new DirectoryInfo(Application.persistentDataPath + "/Saves/");
            FileInfo[] filesInfo = directoryInfo.GetFiles();
            foreach (FileInfo f in filesInfo)
            {
                switch (f.Name)
                {
                    case "SaveFile0.json":
                        LoadSaveFile(0);
                        break;
                    case "SaveFile1.json":
                        LoadSaveFile(1);
                        break;
                    case "SaveFile2.json":
                        LoadSaveFile(2);
                        break;
                }
            }
            finished = true;
            yield return null;
        }

        GameManager.Instance.Loading = false;
    }
```

Note : lors du premier lancement du jeu , le dossier _"C:\Users\*nomUtilisateur*\AppData"_ ne contient pas le dossier _"Saves/"_, on le créer alors a ce moment là.

### Écriture : 

On entend par écriture, le fait de récupérer les données du _GameManager_, de les serialiser et de les écrire sur le fichier de sauvegarde.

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

