Kako ROOM nije odmah ugrađena u Android potrebno je u datoteci "build.gradle.kts **(Module)"** dodati u "dependencies" sljedeće linije.

    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    testImplementation("junit:junit:4.13.2")
    androidTestImplementation("androidx.test.ext:junit:1.1.5")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
    val room_version = "2.6.1"
    implementation("androidx.room:room-runtime:$room_version")
    annotationProcessor("androidx.room:room-compiler:$room_version")
    // To use Kotlin Symbol Processing (KSP)
    ksp("androidx.room:room-compiler:$room_version")
    // optional - Kotlin Extensions and Coroutines support for Room
    implementation("androidx.room:room-ktx:$room_version")
    // optional - RxJava2 support for Room
    implementation("androidx.room:room-rxjava2:$room_version")
    // optional - RxJava3 support for Room
    implementation("androidx.room:room-rxjava3:$room_version")
    // optional - Guava support for Room, including Optional and ListenableFuture
    implementation("androidx.room:room-guava:$room_version")
    // optional - Test helpers
    testImplementation("androidx.room:room-testing:$room_version")
    // optional - Paging 3 Integration
    implementation("androidx.room:room-paging:$room_version")

![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/e515afdb-1d24-47bf-8f1c-afdb1b1d2681)
![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/5a4c39ef-dc99-4609-8821-979de7e7b652)

U plugins u istoj datoteci dodati sljedeće
`id("com.google.devtools.ksp")`

![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/e8c5d63a-c36d-4bca-bc4f-0d65d8de19f9)

Kako ksp nije ugrađen u Android potrebno je u datoteci "build.gradle.kts **(Project)"** dodati u "plugins" sljedeću liniju. 
`id("com.google.devtools.ksp") version "1.9.22-1.0.17" apply false`

![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/40b06542-5563-4c48-be59-6272ef762a48)

**NAKON ZAVRŠETKA KLIKNUTI NA SYNC NOW (prikazat će se mala obavijest nakon uređivanja datoteke)**

***

## Nadogradnja izbornika

U menu direkotoriju prethodno smo kreirali AppBar.
Upravo ćemo taj AppBar iskoristit kako bi mogli dodati još jednu ikonu za prikaz analize podataka.
Koristeći prethodno znanje napravimo ikonu i dodajmo ju na naš AppBar. 

       <item
        android:id="@+id/analytics"
        android:title="@string/analytics"
        android:icon="@drawable/(promjeni i ne diraj id)"
        app:showAsAction="ifRoom"/>

***
U naš projekt dodati ćemo još jedan _activity_ koji će nam služiti za prikaz podataka iz baze (ako to bude dovršeno 👍)
Ime activitja neka bude `AnalyticsActivity`
***
U naš _MainActivity_ koristeći prethodno definiranu metodu _onOptionsItemSelected_, modajemo još jedan _poziv_ da kada pritisnemo našu novu ikonu otvaramo novi _activity_. 

     R.id.analytics ->{
                val intent = Intent(this, AnalyticsActivity::class.java)
                startActivity(intent)
            }

***
Zadnja stvar u ovoj datoteci je funkcija koja šalje signal da želimo nešto upisati u bazu

     private fun insertDataToDatabase() {
        mUserViewModel = ViewModelProvider(this).get(UserViewModel::class.java)
        val name = findViewById<TextView>(R.id.plainTextName).text.toString()
        val time = LocalTime.now()
        val timeString = time.toString() // this stores the value of time
        if(TextUtils.isEmpty(name)){
           Log.e("Dabase", "User didn't enter it's name")
            brojac --
            Toast.makeText(applicationContext,
                getString(R.string.enter_your_name), Toast.LENGTH_SHORT).show()
        }else{
            val user = User(0, name, timeString, brojac)
            mUserViewModel.addUser(user)
        }
    }

     private lateinit var mUserViewModel: UserViewModel

***

## Kreiranje paketa i strukture

Na naš _com.example.androidtest_ stisnemo desni klik i odaberemo new. Sljedeće odaberemo _package_. Imenujemo ga proizvoljno, (data, ili nešto smisleno).

![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/bd09553a-04c3-4a84-9641-bf5627541714)

***

U istom package-u kreirati ćemo 6 datoteka. 

1. data > new > kotlin class/file > i imenujemo ga **User**
1. data > new > kotlin class/file > iz izbornika odaberemo interface > i imenujemo ga **UserDao**
1. data > new > kotlin class/file > i imenujemo ga **UserDatabase**
1. data > new > kotlin class/file > i imenujemo ga **UserRepository**
1. data > new > kotlin class/file > i imenujemo ga **UserViewModel**
1. data > new > kotlin class/file > iz izbornika odaberemo file> i imenujemo ga **ListAdapter**

![image](https://github.com/Kemilab/SQLite-Android/assets/105297178/e49ad743-e372-4a61-9f0a-edf28f3a3f3a)


***


## Popunjavanje datoteka
**[Poveznica na data package](https://github.com/Kemilab/SQLite-Android/tree/main/app/src/main/java/com/example/androidtest/data)**


***


## Objašnjenja
## User
**Ukratko, sa našom bazom ne komuniciramo direktno.**
Ako otvorite User.kt, možete vidjeti strukturu naše baze. Struktura je kreirana u data klasi user. Sama klasa je anotirana sa _@Entity(tableName = "analysis")_ slično kao i u SQL definiramo naziv naše tablice.

## UserDao 
Dao je naš _data access object_. To je interface koji nam omogućava komunikaciju sa bazom
Svaka metoda ima svoju pripadajuću SQL sintaksu. Iz samog upita nad bazom može se iščitati koja metoda što radi

## UserDatabase
_@Databse(entities = [User::class], version = 1, exportSchema = false)_ stvaramo ROOM database i dodajemo njenu konfiguraciju. Metoda getDatabase stvaram privremenu instancu naše baze, koja se kada završimo upis u bazu uništava. Ovo je jako bitno kako bi bili sigurni da je integritet podataka uvijek isti.

## UserRepository 
Na početku je bilo rečeno kako mi nikada direktno ne "pričamo" sa bazom. Upravo nam ova datoteka služi kao _middleman_ za naš UI i bazu. Koristeči naš interface UserDao u listu LiveData upisujemo cijeli sadržaj baze.
Metoda addUser dodaje novi zapis u bazu nakon što korisnik napravi 10 koraka. Metoda delete briše sadržaj naše baze (sam SQL upit možemo naći u UserDao).

## UserViewModel
ViewModel su naša "vrata" za implementaciju naše baze svugdje u aplikaciji. Deklarirajući sam ViewModel u bilom kojem dijelu aplikaciju možemo brisati, pisati i uređivati podatke u bazi.

## ListAdapter
Na kraju naš adapter "pročešljava" podatke iz naše liste. I služi za prikaz podataka u našem RecyclerView. 

***
## Prikaz podataka u našem Analytics Activity
[Kod za Analytics Activity](https://github.com/Kemilab/SQLite-Android/blob/main/app/src/main/java/com/example/androidtest/AnalyticsActivity.kt)

## Kod za naš xml za analytics
[xml file](https://github.com/Kemilab/SQLite-Android/blob/main/app/src/main/res/layout/activity_analytics.xml)
Ovdje koristimo recyclerview. On nam omogućava prikaz samo podataka koji korisnik vidi, dok se ostali učitavaju kako korisnik lista. To ja odličan način smanjivanja količine potrebne memorija u aplikaciji.
