# 📱 Lab 20 — Room + MVVM (Android Java)

---

## 🎯 Compétences visées

Comprendre la différence entre :

* Une application codée directement dans l’Activity
* Une application structurée selon l’architecture **MVVM**

Comprendre le rôle de chaque couche :

* **Entity** : structure des données
* **DAO** : accès aux données
* **RoomDatabase** : base SQLite
* **Repository** : intermédiaire
* **ViewModel** : logique UI + gestion état
* **LiveData** : observation automatique
* **RecyclerView** : affichage liste

Comprendre :

* Pourquoi Room ne doit pas être exécuté sur le thread principal
* Comment ViewModel résout les problèmes de rotation
* Limites du ViewModel (process death)

---

## 📱 Résultat attendu

Application contenant :

* Champ titre
* Champ description
* Bouton ajouter
* Liste des notes
* Suppression par clic long
* Persistance locale (Room)

---

## ⚙️ Étape 1 — Création du projet

**Configuration :**

* Nom : `RoomMVVMDemo`
* Langage : Java
* Min SDK : 24

### Dépendances

```gradle
def room_version = "2.8.4"
def lifecycle_version = "2.9.3"

implementation "androidx.room:room-runtime:$room_version"
annotationProcessor "androidx.room:room-compiler:$room_version"
implementation "androidx.room:room-livedata:$room_version"

implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"

implementation "androidx.recyclerview:recyclerview:1.4.0"
implementation "androidx.cardview:cardview:1.0.0"
```

---

## 🗂️ Étape 2 — Structure des packages

```
com.example.roommvvmdemo
│
├── data
│   ├── local
│   │   ├── Note.java
│   │   ├── NoteDao.java
│   │   └── NoteDatabase.java
│   └── NoteRepository.java
│
├── ui
│   ├── MainActivity.java
│   └── NoteAdapter.java
│
└── viewmodel
    └── NoteViewModel.java
```

---

## 🧩 Étape 3 — Entity

```java
@Entity(tableName = "notes_table")
public class Note {

    @PrimaryKey(autoGenerate = true)
    private int id;

    private String title;
    private String description;

    public Note(String title, String description) {
        this.title = title;
        this.description = description;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getTitle() { return title; }
    public String getDescription() { return description; }
}
```

---

## 🧠 Étape 4 — DAO

```java
@Dao
public interface NoteDao {

    @Insert
    void insert(Note note);

    @Delete
    void delete(Note note);

    @Query("DELETE FROM notes_table")
    void deleteAllNotes();

    @Query("SELECT * FROM notes_table ORDER BY id DESC")
    LiveData<List<Note>> getAllNotes();
}
```

---

## 🗄️ Étape 5 — Database

```java
@Database(entities = {Note.class}, version = 1, exportSchema = false)
public abstract class NoteDatabase extends RoomDatabase {

    public abstract NoteDao noteDao();

    private static volatile NoteDatabase instance;

    public static NoteDatabase getInstance(Context context) {
        if (instance == null) {
            synchronized (NoteDatabase.class) {
                if (instance == null) {
                    instance = Room.databaseBuilder(
                            context.getApplicationContext(),
                            NoteDatabase.class,
                            "notes_database"
                    ).fallbackToDestructiveMigration().build();
                }
            }
        }
        return instance;
    }
}
```

---

## 🔄 Étape 6 — Repository

```java
public class NoteRepository {

    private final NoteDao noteDao;
    private final LiveData<List<Note>> allNotes;
    private final ExecutorService executorService;

    public NoteRepository(Application application) {
        NoteDatabase database = NoteDatabase.getInstance(application);
        noteDao = database.noteDao();
        allNotes = noteDao.getAllNotes();
        executorService = Executors.newSingleThreadExecutor();
    }

    public void insert(Note note) {
        executorService.execute(() -> noteDao.insert(note));
    }

    public void delete(Note note) {
        executorService.execute(() -> noteDao.delete(note));
    }

    public void deleteAllNotes() {
        executorService.execute(noteDao::deleteAllNotes);
    }

    public LiveData<List<Note>> getAllNotes() {
        return allNotes;
    }
}
```

---

## 🧩 Étape 7 — ViewModel

```java
public class NoteViewModel extends AndroidViewModel {

    private final NoteRepository repository;
    private final LiveData<List<Note>> allNotes;

    public NoteViewModel(@NonNull Application application) {
        super(application);
        repository = new NoteRepository(application);
        allNotes = repository.getAllNotes();
    }

    public void insert(Note note) { repository.insert(note); }
    public void delete(Note note) { repository.delete(note); }
    public void deleteAllNotes() { repository.deleteAllNotes(); }
    public LiveData<List<Note>> getAllNotes() { return allNotes; }
}
```

---

## ⚠️ Bonnes pratiques importantes

* Ne jamais exécuter Room sur le thread principal
* Utiliser ExecutorService pour les opérations
* Utiliser LiveData pour mise à jour automatique UI
* Séparer les responsabilités (MVVM)

---

## ✅ Conclusion

Ce lab permet de comprendre :

* Architecture moderne Android (MVVM)
* Persistance avec Room
* Gestion du cycle de vie avec ViewModel
* Mise à jour automatique avec LiveData

L’application obtenue est **propre, maintenable et scalable** 🚀

---

📌 Prochaine étape : Ajouter RecyclerView + UI complète (à venir)
