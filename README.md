# Notes by Himans – APK kaise banayein (bina computer tools ke)

1. github.com par free account banao -> New repository (naam: NotesByHimans).
2. "uploading an existing file" se is folder ki saari files upload karo (app/, build.gradle.kts, settings.gradle.kts, gradle.properties).
3. `.github/workflows/build.yml` bhi upload karo. Agar hidden folder upload na ho:
   Add file -> Create new file -> naam likho `.github/workflows/build.yml` -> file ka content paste karo.
4. Upar "Actions" tab -> "Build APK" -> Run workflow. 5-8 minute lagte hain.
5. Run khatam hone par neeche "Artifacts" me NotesByHimans-apk download karo -> zip kholo -> app-debug.apk phone me install karo
   (Settings me "Install unknown apps" allow karna padega).

Android Studio se: folder open karo -> Build > Build APK(s).
Koi build error aaye to poora error text bhej dena.
