# Contexto del proyecto: Ziva (prototipo-enactus)

> Documento de contexto para cualquier IA o persona. Léelo en lugar de reanalizar todos los archivos.
> **Última actualización:** 2026-12-18 · **Último commit confirmado al cerrar:** `2d8fba6` (los cambios nuevos de `android/`, `.gitignore` y esta actualización quedan sin commit por regla) · **Rama:** `main`
> **Fase 3 ejecutada (versión feria Android):** se creó la aplicación Android nativa en `android/` manteniendo intacta la web en raíz para no afectar GitHub Pages antes de la feria.
> Antes de continuar, lee la sección 8 «Pendientes» y la última fila de la sección 11.

## 1. Propósito
Ziva es un asistente móvil de accesibilidad auditiva para personas sordas o con hipoacusia. Este repositorio es un **prototipo MVP clickeable** (no hay IA, micrófono ni backend reales) para presentar en la **Competencia Nacional de Emprendimiento Social de Enactus México**.

Tres pilares:
1. **Alertas críticas de seguridad:** sirenas, alarmas, disparos, choques, gritos. Muestran pantalla completa, dirección del sonido y vibración.
2. **Transcripción y detección de nombre:** subtítulos en vivo y resalte cuando alguien dice el nombre del usuario (ejemplo: «Daniela»).
3. **Comunicador visual y SOS:** texto en pantalla grande, frases rápidas y envío de ubicación.

Modelo de negocio (en la landing): Gratis (\$0 MXN, alertas críticas siempre gratis, 2 perfiles), Premium Individual (\$79 MXN/mes) y Campus/Empresa (B2B, convenio institucional). Alineado a ODS 3, 4 y 10.

## 2. Estado del repositorio
- Remoto: `origin` → `https://github.com/caneklugo/ziva-app.git`
- Commits: `8b866f5` (landing y prototipo rediseñado) y `a50728f` (tipografía editorial, marca morada, responsive móvil).
- Sin CI, sin tests, sin `package.json`.
- Archivos de documentación añadidos en la sesión de configuración: `PROJECT_CONTEXT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md` (reescrito), `.gitignore`.
- No hay `.env.example`: no existen variables de entorno. Crearlo cuando haya backend o APIs.

## 3. Stack
- **Web (raíz):** HTML + CSS + JavaScript vanilla, sin build ni dependencias; desplegado en GitHub Pages desde `main` / raíz (ver `DEPLOY.md`).
- **App Android (`android/`):** Kotlin + Jetpack Compose + Material 3 (MVVM, `minSdk = 26`, `targetSdk = 35`, `applicationId = "mx.ziva.app"`), fuentes Poppins y Playfair Display embebidas offline en `res/font/`, detección real de sonidos offline con **TensorFlow Lite + YAMNet** (`yamnet.tflite` y `yamnet_label_list.txt` en `assets/`), transcripción en vivo real con `SpeechRecognizer` (`es-MX`), voz con `TextToSpeech`, vibración con `VibrationEffect` y notificaciones de alta prioridad reflejables en smartwatch (Galaxy Watch 5).

## 4. Estructura de archivos
| Archivo | Líneas aprox. | Descripción |
|---|---|---|
| `index.html` | 1563 | Landing: navbar compacta (58 px), hero centrado de 2 columnas (iframe de `app.html` a la izquierda y título/botón a la derecha, sin badge superior), problema y estadísticas (`#problema`), 3 pilares (`#funciones`), catálogo de sonidos (`#alertas`), precios (`#modelo`, con botón de Campus & Empresa enlazado al Instagram `@enactustecmicuu`), bloque Compromiso Enactus (ODS 10, 9 y 4 + logo circular de Enactus Tecmilenio Chihuahua con enlace a Instagram) + Tracking Record en línea de tiempo escalonada de 5 hitos con lightbox (`#impacto`), footer. Variables CSS en `:root` (tema claro, paleta azul `#325978` / `#0D243B` / `#A7CADF`, alertas en `#730F1A`). |
| `app.html` | 2347 | Prototipo móvil Ziva: barra inferior de **4** pestañas (`Inicio`, `Transcripciones`, `Hablar`, `Aprende`; `Perfil` se abre desde el icono superior derecho en `Inicio` o desde «Ver Premium»), escucha pausable tocando el círculo radar (cambia a icono de micrófono cruzado), carpetas navegables con reproductor simulado en Premium, modal para renombrar y elegir carpeta al guardar transcripción (Premium), fichas de Recientes con fecha dinámica y degradado, y avisos tipo notificación con colores por sentido (`success`, `info`, `error`). |
| `assets/tracking-record/` | — | 5 fotos originales del recorrido (`1-...` a `5-pej.jpeg`), `hub-chih-logo.png` y subcarpeta `thumbs/` con las 5 miniaturas recortadas en `16:9`. (`descripciones.md` local está ignorado en `.gitignore`). |
| `Main.dc.html` | 834 | **Prototipo legado «Señal».** Design Component (`<x-dc>`) con clase `Component extends DCLogic`. Azul, Atkinson Hyperlegible. No enlazado. |
| `support.js` | — | Runtime generado de dc (minificado). No editar. |
| `vendor/react.js`, `vendor/react-dom.js` | — | React de producción minificado. |
| `README.md`, `DEPLOY.md` | — | Instrucciones de arranque y despliegue. |
| `android/` | — | App móvil nativa Android de Ziva (Kotlin + Jetpack Compose, YAMNet TFLite offline, `SpeechRecognizer` en vivo con detección de nombre, `TextToSpeech`, `VibrationEffect` y notificaciones para Galaxy Watch 5). Genera `android/app/build/outputs/apk/debug/app-debug.apk`. |

Puntos de entrada: `index.html` (landing) → `app.html` (prototipo). `Main.dc.html` es independiente.

## 5. `app.html` (prototipo vigente)
**Pestañas** (`switchTab`): barra inferior de 4 pestañas — Inicio (`#tab-inicio`), Transcripciones (`#tab-transcripciones`), Hablar (`#tab-hablar`), Aprende (`#tab-aprende`). Perfil (`#tab-perfil`) se abre desde el botón superior en Inicio o desde los avisos de Premium. Activa marcada en Black cherry (`#730F1A`).

**Estado global** (`state`): `tab`, `isListening`, `isPremium`, `profile`, `activeAlerts`, `history`, `transcriptTab`, `folders`, `openFolder`, `player`, `transcripts`, `live`, `audioCtx`.

**`ALERTS` (7 sonidos de sección 10):** `nombre`, `timbre`, `sirena` (Ambulancia/Policía), `grito`, `claxon`, `llanto` (Llanto de bebé), `alarma` (Sismo/Incendio). Cada una define título, subtítulo, dirección, ícono, prioridad, patrón de vibración y tono.

**Lógica Free vs Premium (`togglePremium`):**
- **Free:** 2 perfiles (`Universidad` y `Casa`), máximo 3 alertas en el feed de Inicio, todas las alertas protegidas/activas por seguridad, carpetas bloqueadas (pero con botón `+ Nueva transcripción en vivo` funcional que guarda directo en Recientes).
- **Premium (Demo):** perfiles ilimitados (`Universidad`, `Casa`, `Trabajo`, `Calle`), historial completo de alertas, carpetas navegables con vista de transcripciones y reproductor simulado, renombrado y asignación de carpeta al guardar nota en vivo, búsqueda en transcripciones y switches de `activeAlerts` funcionales en Ajustes.

**Otras vistas y avisos:** modal de alerta fullscreen en degradado Dark blue (solo botón `Entendido`), `Hablar` (caja de texto + pizarrón ≥ 48 px + `speechSynthesis` + 6 frases rápidas + `S.O.S.`), `Aprende` («Dudas y Definiciones» con diccionario local de modismos/términos) y `showToast(msg, type)` con tarjetas inferiores de fondo tenue y barra izquierda según el tipo (`success` verde, `info` azul, `error` vino). Todo simulado en cliente, sin persistencia ni red.

## 6. `Main.dc.html` («Señal», legado)
Primer prototipo exportado de una herramienta de diseño. Marca provisional «Señal», paleta azul y fuente Atkinson Hyperlegible.
- Onboarding de 3 preguntas (comunicación, grado de pérdida, lugar de uso).
- Pestañas: Inicio, Transcribir, Comunicar, Leer, Ajustes.
- Alertas: sirena, nombre, timbre, claxon, alarma, grito.
- Módulo «Aprender a leer»: vocabulario, glosa LSM, español fácil, dactilología y quiz.
- Dispositivos (micrófono externo, foco inteligente, auxiliar auditivo, smartwatch «próximamente»), perfiles con bloqueo Premium.
- Requiere servidor HTTP (no `file://`).

## 7. Decisiones de diseño y resumen de bocetos
- **Marca vigente:** **Ziva**, tema claro. «Señal» es el nombre provisional del prototipo legado.
- **Paleta:** Sky blue (`#A7CADF`), Blue jeans (`#325978`, botón primario y texto secundario), Dark blue (`#0D243B`, texto principal y fondos destacados), Silver stars (`#B8C3C7`, bordes y separadores), Black cherry (`#730F1A`, alertas críticas, pestaña activa y S.O.S.). Fondo de página `#F3F7FA` y tarjetas `#FFFFFF` / `#E8F0F6`.
- **Tipografía:** Playfair Display (títulos principales), Poppins (SemiBold para logotipo, botones y menús; Medium para subtítulos; Regular para textos y descripciones; Bold para cifras).
- **Principio:** las alertas de seguridad siempre son gratuitas.
- **Resumen visual de `docs/bocetos/`** (carpeta local excluida de Git):
  - `vision-app-movil.png`: mockup en tema claro con 5 pantallas (Inicio, Transcripciones, Alerta fullscreen en degradado Dark blue, Dudas y Definiciones tipo chat, Perfil con Free y Ziva Premium) + lema «Escucha · Transcribe · Aprende».
  - `logo-1-provisional.jpg`: oreja (Sky blue) con signo de interrogación y burbuja de chat de 3 puntos (Blue jeans) y 3 rayas de sonido (Black cherry) + «Ziva». En `index.html` se usa una aproximación SVG transparente hasta tener el original.
  - `wireframe-pestaña-inicio.jpg` y `wireframe-pestaña-hablar.jpg`: definen barra inferior de **5 pestañas** (Inicio, Transcripciones, Hablar, Aprende, Perfil). «Hablar» incluye caja «Escribe tu mensaje» (Mostrar/Borrar), 6 frases rápidas y botón S.O.S.
- **Decisiones cerradas para Fase 2:** Free incluye 2 perfiles (Casa y Universidad) y últimas 3 alertas; Premium incluye perfiles ilimitados, historial completo y carpetas de transcripción (con botón visible para iniciar nueva transcripción en Free); se elimina «Ver en el mapa» de la pantalla de alerta.

## 8. Problemas conocidos y pendientes
| Estado | Asunto |
|---|---|
| Resuelto | CSS duplicado y roto en `app.html` (~líneas 156-160, regla `.profile-pill`). |
| Resuelto | Identidad visual azul y tipografías Poppins + Playfair Display aplicadas en `index.html` y variables de `app.html` (Fase 1). |
| Resuelto | **Fase 2:** `app.html` rediseñado según `docs/bocetos/` y decisiones cerradas (5 pestañas, 7 alertas, Hablar, Dudas con IA simulada, Perfil Free/Premium real). |
| Resuelto | `user-scalable=no` eliminado de `app.html`; switches de `activeAlerts` y perfiles ahora cambian el comportamiento real en Premium. |
| Resuelto | **Fase 3 (base y funciones reales para feria en Android):** se definieron todas las decisiones abiertas (`mx.ziva.app`, monorepo con `android/` separado y web en raíz para no romper GitHub Pages, Kotlin + Jetpack Compose, Android SDK ligero local, Galaxy Watch 5 vía notificaciones enriquecidas y «Aprende» offline). Se implementó y compiló `app-debug.apk` con detección real YAMNet (sirenas, alarmas, timbre, claxon, llanto, grito), transcripción en vivo con detección de nombre editable, Hablar con TTS y SOS, vibración real y 4 pruebas unitarias verdes. |
| Resuelto | **Pruebas v1 en Galaxy S22 5G + Galaxy Watch 5:** confirmada detección real de sirena/ambulancia, timbre, claxon y alarma de incendio (YAMNet), vibración + notificación en Galaxy Watch 5, transcripción en vivo con detección de nombre, TTS en Hablar, chips en Aprende y flujo Free/Premium. |
| Pendiente | **Instalar y probar v2 en Galaxy S22 5G + Watch 5 (antes de la feria):** instalar `android/app/build/outputs/apk/debug/app-debug.apk` (`0.2.0-feria`), validar monitoreo en segundo plano con pantalla bloqueada, probar botón `Descargar español` / transcripción sin internet, verificar alarma sonora S.O.S., teclado en Hablar/Aprende y mover transcripciones sin carpeta en Recientes. |
| Pendiente | **Reorganización posterior a la feria y hospedaje:** después de la feria, decidir si mover la web a `web/` (configurando GitHub Actions para Pages) y apartar el legado en `legacy/`, además de definir hospedaje si el repo pasa a privado. |
| Resuelto | **Revisión visual en navegador** de `index.html` y `app.html` (hecha en vivo con `live-server` durante los ajustes de frontend del 18 al 20 de nov). Queda pendiente únicamente probar en un celular físico real (vibración háptica y `speechSynthesis`). |
| Resuelto | Se agregó en `index.html` (`#impacto`) el bloque de Compromiso Enactus (ODS 10, 9 y 4 + logo de Enactus Tecmilenio Chihuahua enlazado a Instagram) y el **Tracking Record** en línea de tiempo de 5 hitos con fotos, miniaturas `16:9` y lightbox. |
| Pendiente | En `app.html`, añadir carpeta fija/vista para transcripciones sin carpeta o botón «Mover a…» (propuesta pendiente de implementar, ya que hoy solo se muestran en `Recientes`). |
| Pendiente | Reemplazar el SVG aproximado del logo por el archivo original con fondo transparente cuando el usuario lo suba. |
| Pendiente | Alinear textos de `index.html` con la sección 10 (landing dice «9 situaciones críticas» y lista 8 sonidos; faltan llanto de bebé y timbre, sobran disparos/explosiones). |
| Pendiente | La landing menciona tarjeta de identidad; evaluar si se incluye en la app o se ajusta el texto de `index.html`. |
| Pendiente | Las estadísticas de la landing (+2.3M, 82 %, 100 %) no tienen fuente en el repo. |
| Pendiente | `DEPLOY.md` incluye pasos que ya no aplican (el remoto ya existe). |
| Pendiente | Revisar la codificación de `README.md` y `DEPLOY.md` si se ven caracteres raros en la terminal. |

## 9. Glosario
- **LSM:** Lengua de Señas Mexicana.
- **Hipoacusia:** pérdida auditiva parcial.
- **ODS:** Objetivos de Desarrollo Sostenible de la ONU.
- **Freemium:** plan gratuito con funciones de pago.
- **Enactus:** red de estudiantes que desarrollan proyectos de emprendimiento social.

## 10. Contexto adicional del equipo
IMPORTANTE: El proyecto se divide en 2 (por el momento, puede cambiar el enfoque más adelante), con la landing page, basicamente todo lo que estamos trabajando hasta ahora, y por otro lado y lo más importante, con lo que trabajaremos más tiempo (supongo), la app móvil primero para android como un sdk (aun no estoy seguro ni lo he planeado bien).
Ahora mismo quiero cambiar colores y fuentes en base a algunos bocetos en imagenes que tengo, por lo que sería util tener donde subir dichas imagenes para que las repliques en el prototipo de la app movil. Sin embargo primero trabajemos con lo que ya existe, que es la landing page. Asi que primero cambiamos colores y fuentes de la landing page, en base a las imagenes de como visualizo la app, y despues empezamos a planear el desarrollo de la aplicación. A continuación la información que hasta ahora tengo aterrizada.

Segmentación del mercado: personas sordas y con poca audición.

Funciones planeadas (para estas funciones también podemos dejarlas por etapas, las que se pueden implementar sin mucha complicación en la primera versión, y despues las que necesitan investigación y un desarrollo más extenso. También las fases pueden ser primero con funciones gratis y luego las preemium, es solo un ejemplo):
Detectar cualquier alarma:
    Que digan su nombre
    Timbre
    Ambulancia/ Policia
    Grito
    Claxon de vehículos
    Llanto de bebe
    Alarma de emergencia tipo de terremoto, incendio
Transcripcion de conversacion en tiempo real:
    Para lo premium que se guarde el historial y puedan guardar cada conversación en carpetas dependiendo el tipo de conservación y hasta por clase.
Últimos eventos escuchados (premium).
    Selección de qué alertas quieren escuchar esto es premium y para no afectar que en la versión normal tengan todas las alertas activadas.
Perfiles por el lugar en el que se esté (premium).
    Parte de voz que es lo de botones para comunicarse básicos y poner la cajita para que ellos escriban lo que sea y se diga: 
        Botón de s.o.s
        Hola, soy sordo
        Gracias
        ¿Puedes decirlo más lento?
        ¿Puedes escribirlo?
        No te entendi
        Necesito ayuda
Dudas/ Definiciones es decir un área de aprendizaje con ia, como si fuera un chat, para cosas que no entiendan y les expliquen para sordos como lo de camarón que se duerme se lo lleva la corriente.

Fuentes: 
Logotipo Ziva: Poppins SemiBold
Titulos principales: Playfair Display
Subtitulos: Poppins Medium
Textos y descripciones: Poppins Regular
Botones y menús: Poppins SemiBold

Colores:
Sky blue #A7CADF
Blue jeans #325978
Dark blue #0D243B
Silver stars #B8C3C7
Black cherry #730F1A

## 11. Historial de sesiones
| Fecha | Qué se hizo |
|---|---|
| 2026-11-17 | Análisis completo del repositorio. Se crearon `PROJECT_CONTEXT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` y `.gitignore`. Se reescribió `README.md`. Se corrigió el CSS roto de `app.html`. Sin commit. |
| 2026-11-17 | Fase 1 ejecutada: se ignoró `docs/bocetos/` en `.gitignore`, se aplicó la paleta azul clara (`#A7CADF`, `#325978`, `#0D243B`, `#B8C3C7`, `#730F1A`) y fuentes Poppins + Playfair Display en `index.html`, se reemplazó el logo por una aproximación SVG transparente, se retiró la etiqueta Enactus de la navbar, se actualizaron las variables `:root` de `app.html`, y se actualizaron `AGENTS.md` y `PROJECT_CONTEXT.md`. Sin commit. |
| 2026-11-17 | Fase 2 ejecutada: rediseño completo de `app.html` con 5 pestañas (`Inicio`, `Transcripciones`, `Hablar`, `Aprende`, `Perfil`), 7 alertas de sección 10, modal de alerta en degradado Dark blue sin botón de mapa, lógica real de Free vs Premium y mejoras de accesibilidad (sin `user-scalable=no`, objetivos ≥ 44 px). Actualizado `PROJECT_CONTEXT.md`. Sin commit. |
| 2026-11-18 | **Pausa.** Se revisó `git status`, se redactó el plan de organización del repositorio y de la Fase 3 (Android) y se entregó al usuario un prompt para investigar hospedaje con repo privado. No se modificó código en esta sesión. Se hizo el commit de pausa `docs: pausa del plan principal, cambios en curso` con todo lo de las Fases 1 y 2 (`README.md`, `app.html`, `index.html`, `.gitignore`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `PROJECT_CONTEXT.md`). |

| 2026-11-18 a 2026-11-20 | **Ajustes puntuales de frontend (8 puntos):** (1) se quitó Perfil de la barra inferior de `app.html` (`47d9e91`); (2) el círculo radar de Inicio pausa/reanuda la escucha con icono de micrófono cruzado (`38b36c5`); (3) carpetas navegables con reproductor simulado en Premium (`239d4d5`); (4) renombrar y asignar carpeta al guardar nota en vivo en Premium + nuevo diseño de 3 renglones con fecha dinámica y degradado en Recientes (`940ae6d`); (5) avisos `showToast` tipo tarjeta con fondo tenue y colores por sentido (`5ced143`); (6) botón Campus & Empresa en `index.html` enlazado a Instagram `@enactustecmicuu` (`f12e033`); (7) sección Compromiso Enactus + Tracking Record de 5 hitos con `assets/tracking-record/` (`thumbs/` `16:9` + lightbox), logo circular y `.gitignore` actualizado (`006950c`); (8) reacomodo del hero de `index.html` (sin badge superior, navbar de 58 px, 2 columnas centradas con prototipo completo a la izquierda y texto a la derecha, sin texto bajo el teléfono). Etiquetas `base-inicio-ajustes-frontend` y `base-punto-01` a `base-punto-08` creadas. |
| 2026-12-17 | **Fase 3 (App Android nativa para feria):** se instaló Android SDK ligero (Command-line Tools + `platform-tools` `adb` + `platforms;android-35` + `build-tools`), se actualizó `.gitignore` y se creó el proyecto nativo en `android/` (Kotlin + Jetpack Compose + Material 3, `mx.ziva.app`) replicando fielmente `app.html` con fuentes offline Poppins/Playfair Display y funciones reales: detector offline YAMNet (`yamnet.tflite`, prioridad en sirenas/ambulancia y alarmas, radar animado por amplitud real del micrófono), transcripción en vivo real con `SpeechRecognizer` (`es-MX`) y detección de nombre editable, `TextToSpeech` + `VibrationEffect` + notificaciones de alta prioridad hacia Galaxy Watch 5, y diccionario ampliado offline en «Aprende». Se ejecutaron `testDebugUnitTest` (4/4 pruebas pasando) y `assembleDebug` (`app-debug.apk` generado). Se instaló exitosamente el APK en el Galaxy S22 5G por `adb` y se dejó configurado hasta el paso 6 (permisos, Galaxy Watch 5 y voz offline); pendientes solo las pruebas en vivo del paso 7. |

| 2026-12-18 | **v2 del APK Android (`0.2.0-feria`):** tras pruebas reales exitosas en Galaxy S22 5G y Galaxy Watch 5, se implementaron 6 mejoras + monitoreo continuo: (1) `ZivaMonitorService` (`ForegroundService` de micrófono) para escuchar sirenas/alarmas en segundo plano con pantalla bloqueada; (2) alarma sonora bitonal fuerte (`USAGE_ALARM`) en S.O.S. con indicador visual y botón `Silenciar alarma`; (3) soporte offline Android 13+ en `LiveTranscriber` (`createOnDeviceSpeechRecognizer`, `checkRecognitionSupport`, `triggerModelDownload`, `<queries>` para `RecognitionService` y botón de descarga/ajustes en Transcripciones); (4) `imePadding()` + ocultar barra inferior al abrir teclado en Aprende y auto-ocultar teclado al abrir pizarrón en Hablar; (5) acción `📁 Mover` + modal `MoveNoteFolderSheetModal` para clasificar notas desde Recientes en Premium; (6) texto aclaratorio en el simulador de respaldo de Inicio. Compilado `app-debug.apk` (35.9 MB) con 4/4 pruebas unitarias verdes. |
| 2026-12-18 | **Ajuste previo a feria (retiro de marca «Ziva»):** antes de definir el nombre definitivo, se retiró toda mención visible de «Ziva» en `index.html`, `app.html` y la app Android (`strings.xml`, `HomeScreen.kt`, `ProfileScreen.kt`, `ZivaMonitorService.kt`, `ZivaFeedbackManager.kt`, `ZivaViewModel.kt`, `ZivaRepository.kt`). Los encabezados dejan únicamente el logo ligeramente ampliado, `app_name` y títulos usan «Asistente Auditivo» / «Asistente de Accesibilidad Auditiva», y los planes usan «Plan Free» / «Plan Premium» (sin tocar paquetes internos `mx.ziva.app` ni `Main.dc.html`). |

**Estado al cerrar (2026-12-18):**
- **v2 del APK compilada y lista para instalar antes de la feria:** `android/app/build/outputs/apk/debug/app-debug.apk` (`versionCode = 2`, `0.2.0-feria`).
- **Pendiente antes de la feria:** conectar el S22 por USB, correr `adb install -r android\app\build\outputs\apk\debug\app-debug.apk` y validar las mejoras de la v2 (2.º plano, descarga/prueba offline de voz y alarma S.O.S.) junto con los encabezados solo-logo.
- **Nota sobre Git:** los archivos modificados en web (`index.html`, `app.html`), `android/`, `.gitignore` y esta actualización documental quedan sin commit hasta que el usuario lo solicite.
