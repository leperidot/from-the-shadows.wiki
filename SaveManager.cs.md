De la même manière que le _GameManager_ le _SaveManager_ est un singleton static mais lui, permet de gérer la lecture et l'écriture des fichiers de sauvegarde. Pour cela il implémente les fonctions ci dessous :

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

### Création de nouveaux fichier de sauvegarde :

### Surpression d'un fichier de sauvegarde :
