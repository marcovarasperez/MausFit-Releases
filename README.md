<p align="center"><img src="icon.png" width="120" alt="Icono de MausFit"></p>

<h1 align="center">MausFit</h1>

<p align="center">App de gimnasio para Android: rutinas, registro de entrenos, rangos por músculo, estadísticas y un asistente de IA que funciona dentro del móvil.</p>

## Descargar

Descarga el archivo `.apk` de la última versión en **[Releases](../../releases/latest)**.

## Instalar

1. Abre el `.apk` descargado en tu móvil Android.
2. Si Android lo pide, permite **instalar apps de origen desconocido** para tu navegador o gestor de archivos. Es normal en apps que no vienen de Google Play.
3. Pulsa **Instalar**.

Para actualizar, pulsa «Actualizar» cuando MausFit te avise de una versión nueva (desde la 1.0.5). Si tienes la 1.0.4 o una anterior, instala la versión nueva encima. Tus datos se conservan; aun así, guarda antes una copia en *Ajustes › Mis datos*.

## ¿Es segura? Por qué sale un aviso al instalarla

Al descargar o instalar MausFit, tu móvil o tu PC puede avisar de que el archivo podría ser peligroso. **Ese aviso general no significa que hayan encontrado un virus:** significa que la app no viene de una tienda y que el sistema no conoce a quien la ha hecho.

- **En Android:** el navegador avisa con cualquier archivo `.apk`, y Android pide permiso para instalar apps que no vienen de Google Play. Play Protect también puede avisar de que no conoce al desarrollador o recomendar analizar la app.
- **En móviles Xiaomi:** al actualizar desde la propia app puede salir «Aplicación peligrosa» con el motivo «Fuente de instalación peligrosa». Ese motivo se refiere a que la actualización no viene de una tienda. Puedes pulsar «Analizar» para comprobarla.
- **En Windows:** SmartScreen muestra «editor desconocido» porque el programa no tiene un certificado de firma, que es de pago.

### Qué hace y qué no hace

- **Sin anuncios, analítica ni rastreadores.**
- **Tus datos se quedan en tu dispositivo.** Solo salen si activas la copia en tu Google Drive, que va cifrada, o si compartes algo tú.
- **En Android no pide acceso a contactos, ubicación, SMS, llamadas ni micrófono.** Los que usa están en [Permisos](#permisos).
- **Solo se conecta por su cuenta a** GitHub, para ver si hay una versión nueva. Si tú lo activas, también a Hugging Face (para descargar la IA) y a Google (para la copia).

### Cómo comprobarlo

1. **Descárgala solo desde [Releases](../../releases/latest).** Si te llega por otro sitio, no la instales.
2. **Compara el código SHA-256** de tu archivo con el que aparece en Releases. Si no es idéntico, no es el original. En Windows se ve con `Get-FileHash` y el nombre del archivo, en PowerShell.
3. **Analízala tú:** sube el archivo a [VirusTotal](https://www.virustotal.com), que lo revisa con decenas de antivirus.

Si el aviso dice que contiene un **virus concreto**, no la instales y escribe a mausfitcontacto@gmail.com. ¿Prefieres no instalar nada? Usa la [versión web](https://mausfit.github.io/app/).

## Privacidad

- Tus datos (perfil, entrenos, medidas y notas) se guardan **en tu teléfono**, en una base de datos cifrada.
- MausFit **no tiene servidores** ni vende tus datos. Solo salen del móvil si activas una copia o compartes tu informe.
- La IA del Ratón Sabio funciona dentro del teléfono. Solo necesita internet para descargarse una vez.
- Las copias son opcionales y se cifran en el móvil. La automática va a una carpeta privada de tu Google Drive; MausFit no ve el resto de tu Drive.

## Permisos

- **Cámara y fotos:** solo para tus fotos de progreso, si las haces.
- **Vibración y sonido:** avisos del descanso.
- **Notificaciones:** solo la de la sesión en curso, para volver a ella. Es opcional.
- **Instalar aplicaciones:** solo para instalar las versiones nuevas de MausFit cuando pulsas «Actualizar». Android te pide autorizarlo la primera vez y confirmar cada instalación.
- **Internet:** para saber si hay una versión nueva y descargarla, descargar la IA, abrir enlaces externos y guardar la copia automática, si la activas.

## Aviso de salud

MausFit ofrece información general de entrenamiento y nutrición. **No sustituye el consejo de un médico ni de un profesional del deporte.** Consulta a un profesional antes de empezar si tienes una lesión o una enfermedad, si estás embarazada o si hace tiempo que no haces ejercicio. Para inmediatamente si notas dolor en el pecho, mareo o un dolor agudo. Los rangos, RM y recomendaciones son estimaciones.

## Créditos y licencias de terceros

- Catálogo de ejercicios [free-exercise-db](https://github.com/yuhonas/free-exercise-db): dominio público (Unlicense).
- Modelo de IA [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) (Alibaba Cloud): Apache 2.0.
- Iconos [Material Design Icons](https://github.com/Templarian/MaterialDesign): Apache 2.0.
- [Expo](https://github.com/expo/expo) y React Native: MIT.

## Licencia

La app es gratuita. El código no se publica en este repositorio: © MausFit, todos los derechos reservados.

Creada por [marcovarasperez](https://github.com/marcovarasperez).
