# DrumTuner Pro — Proyecto Android (.APK)

## Compilar el APK en GitHub Actions (sin instalar Android Studio)
1. Crea un repositorio nuevo en GitHub (ej. `drum-tuner-android`).
2. Sube el contenido de esta carpeta:
   - `package.json`
   - `capacitor.config.json`
   - `www/index.html` (crea el archivo con la ruta `www/index.html`)
3. Ve a **Actions** → **set up a workflow yourself** → nómbralo `build-apk.yml` (queda en `.github/workflows/build-apk.yml`) y pega el contenido de `.github/workflows/build-apk.yml`.
   - Este workflow **agrega automáticamente el permiso de micrófono (`RECORD_AUDIO`)** en `AndroidManifest.xml`.
4. Ejecuta **Build DrumTuner Android APK** y descarga `DrumTuner-Pro-Android-APK` desde **Summary → Artifacts**.
