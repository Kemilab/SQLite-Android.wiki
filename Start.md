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






