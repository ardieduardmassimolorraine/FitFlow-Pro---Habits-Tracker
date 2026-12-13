# FitFlow Pro - Habits Tracker

Aplicación Android nativa en Kotlin + Jetpack Compose. No usa WebView ni empaqueta la app HTML.

El código fuente del proyecto Android se entrega como archivo ZIP en esta conversación: **FitFlow-Pro-Android-source.zip**.

## Funciones incluidas
- Inicio con resumen de hábitos, pasos, entrenamientos y agua.
- Temporizador por fases con preparación, trabajo, descansos, series y rondas.
- Presets Tabata, HIIT, EMOM y Fuerza.
- Workflows de entrenamiento iniciales basados en las rutinas del HTML original.
- Hábitos diarios, registro por fecha y rachas.
- Podómetro mediante sensor Android TYPE_STEP_COUNTER.
- Agua y recordatorios locales con WorkManager.
- Historial, calendario de actividad, temas, beep, voz y vibración.
- Backup e importación JSON.
- Persistencia local.

## Abrir y compilar
Abrir el proyecto en Android Studio, instalar Android SDK Platform 35 y usar JDK 17. Sincronizar Gradle y ejecutar en un dispositivo Android 8.0 o superior.

## Estado de validación
Este código todavía requiere compilación y pruebas en Android Studio/dispositivo. El entorno que lo generó no dispone de Android SDK ni Gradle, por lo que no se adjunta un APK verificado.

## Limitaciones conocidas de esta iteración
- El podómetro registra pasos mientras la actividad está abierta; aún no hay servicio de primer plano para contar con la app cerrada.
- Los recordatorios de WorkManager pueden retrasarse por el ahorro de batería.
- El editor de workflows está en una primera iteración y la edición granular de todos los ejercicios y descansos individuales necesita pruebas y refinamiento.

Nombre de paquete: `com.fitflowpro.app`
Nombre visible: `FitFlow Pro - Habits Tracker`
