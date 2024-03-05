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

***
