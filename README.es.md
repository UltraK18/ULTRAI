<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Una aplicación de escritorio para trabajar con IA —chat, código, diseño y multimedia—<br>con las suscripciones que ya tienes.**

[Descargar](https://github.com/UltraK18/ULTRAI/releases) · [Incidencias](https://github.com/UltraK18/ULTRAI/issues) · [Idiomas](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI reúne cuatro tipos de trabajo con IA en una sola ventana: conversación, programación en una carpeta de proyecto real, diseño de páginas e interfaces junto a una vista previa en vivo, y generación de imágenes y video en un lienzo. Inicia sesión con las suscripciones que ya pagas —Claude, ChatGPT, Google AI, GitHub Copilot, Grok— o usa claves de API.

La aplicación y tus conversaciones se quedan en tu equipo. Las solicitudes van directamente al proveedor que hayas conectado; no hay ningún servidor de ULTRAI de por medio.

## Descarga

| Sistema | Paquete | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Se actualiza automáticamente |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | La aplicación te avisa cuando sale una nueva versión |
| macOS (Apple silicon · Intel) | `.dmg` | Sin notarizar — al abrirla por primera vez, autorízala en Privacidad y seguridad › Abrir igualmente |
| Android 11 o posterior | `.apk` | Para seguir en el teléfono con el ULTRAI de tu equipo, haz clic en el botón del teléfono, al final de la barra lateral, y escanea el código QR |

Disponible en **[Versiones](https://github.com/UltraK18/ULTRAI/releases)**. Todas las versiones incluyen compilaciones para Windows y Android; las de Linux y macOS llegan con las más importantes, así que elige la versión más reciente que incluya un paquete para tu sistema.

## Cuatro pestañas

- **Chat** — Conversación con cualquier modelo conectado. Cada chat tiene su propia carpeta de trabajo, así que el asistente puede escribir y ejecutar lo que necesite sin tocar tus archivos. Aquí están los proyectos, la memoria y la investigación profunda.
- **Code** — Trabajo en una carpeta de proyecto real. El asistente lee y edita los propios archivos, y un mapa del proyecto muestra dónde está trabajando y qué ha cambiado.
- **Design** — Páginas e interfaces, creadas junto a una vista previa en vivo.
- **Studio** — Imágenes y video en un lienzo infinito. Generar, colocar, editar por capas y abrir hasta cuatro lienzos uno al lado del otro.

Las pestañas comparten la configuración, los modelos y las herramientas conectadas. Cambiar de pestaña nunca interrumpe el trabajo que se está ejecutando en otra.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
    <img src="./assets/chat-light.png" alt="Chat" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## Funciona con las suscripciones que tienes

| Tienes | ULTRAI se conecta mediante |
| :--- | :--- |
| Claude Pro / Max | Claude Code en tu PC |
| ChatGPT Plus / Pro | Inicio de sesión con ChatGPT |
| Cuenta de Google, gratuita o con una suscripción a Google AI | Antigravity CLI en tu PC |
| GitHub Copilot | Inicio de sesión con GitHub |
| SuperGrok / X Premium+ | Inicio de sesión con xAI |
| Claves de API | Anthropic, OpenAI, Google y otros, o cualquier servidor compatible con OpenAI |

Conecta varias y elige el modelo en cada mensaje. Si todavía no hay nada conectado, ULTRAI abre una ventana donde eliges una opción; instala lo necesario y te lleva al inicio de sesión.

## Más que una ventana de chat

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Tareas programadas** — Di «de lunes a viernes a las 9» y se convierte en un trabajo programado real, vinculado a esa conversación. Cuando llega la hora, la tarea aparece allí y empieza el trabajo.
- **Objetivos** — Fija un objetivo y una evaluación independiente juzga cada turno. El asistente no puede dar por terminado su trabajo por su cuenta.
- **Investigación profunda** — Traza un plan, busca y lee en paralelo, y redacta un informe con citas que guardas como archivo.
- **ULTRA** — Para el trabajo que se ramifica dentro de un proyecto de código: un planificador, agentes en paralelo con los modelos que asignes, verificación y, por último, una fusión.
- **Tu teléfono** — La aplicación para Android abre el ULTRAI de tu equipo: los mismos chats, en vivo en ambos lados, con el micrófono, la cámara y las notificaciones del teléfono. En otros teléfonos puedes usar el navegador. Tu equipo tiene que estar encendido y, fuera de casa, los dos dispositivos necesitan una red privada como Tailscale. Si usas ULTRAI en varios equipos, la aplicación guarda una lista de ellos para que elijas.
- **Voz** — Dicta en lugar de escribir, escucha las respuestas en voz alta o habla con el asistente como en una llamada. Para las llamadas necesitas una clave de API de Gemini.
- **Chats que se pasan el trabajo** — Un chat puede pasarle una tarea a otro de cualquier pestaña, por ejemplo a un proyecto de código o a un lienzo de Studio.
- **Probar otro camino** — Pide que se vuelva a generar una respuesta y conserva las dos versiones, o bifurca el chat desde cualquier respuesta; el original se queda como estaba.
- **Señalar el punto exacto** — Selecciona una frase de una respuesta y cítala en tu siguiente mensaje. Pon un marcador en los mensajes a los que vayas a volver.
- **Enseñárselo a alguien** — Guarda un chat o un lienzo como un solo archivo que se abre en cualquier navegador, o como imagen. Tú eliges qué se incluye y lo ves antes, exactamente como lo verán los demás.
- **Tus otras aplicaciones** — Conecta servicios como Notion, Airtable, Linear y Atlassian con solo iniciar sesión.
- **Tu propio Chrome** — Con la extensión del navegador, el asistente trabaja en tu Chrome real, dentro de su propio grupo de pestañas.
- **Tu PC (beta)** — En un chat donde lo actives, el asistente abre programas en tu PC con Windows, hace clic y escribe por ti. Trabaja en segundo plano con su propio puntero y te deja a ti el ratón y el teclado. Cuando algo no se puede hacer así, la pantalla se pone roja para avisarte antes, y solo durante ese tiempo los usa.
- **Memoria que puedes leer** — La memoria es Markdown guardado en tu disco. Cada línea se puede leer, editar o eliminar en Configuración, y una respuesta que haya cambiado la memoria lo indica y te permite deshacer el cambio.

## A tu medida

Los agentes, las habilidades y las secciones del prompt del sistema son simples archivos Markdown en `~/.ultrai`. Edítalos en Configuración o en tu propio editor; los que vienen incluidos se pueden restaurar en cualquier momento. Los servidores MCP se vinculan a un chat, a un proyecto o a todo.

## Privacidad

Las conversaciones y la configuración se guardan en tu equipo. No hay cuenta de ULTRAI, ni servidor de ULTRAI, ni telemetría. Las imágenes que adjuntas pierden los datos de ubicación y de la cámara antes de que las vea una IA.

## Construido con

Tauri 2 y SolidJS, con un backend en Rust empaquetado como un único binario.

<a name="languages"></a>

## Idiomas

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licencia

ULTRAI es software gratuito, tanto para uso personal como comercial. El código fuente no se publica; este repositorio solo distribuye las versiones.

ULTRAI nació como un fork de [opencode](https://github.com/sst/opencode) y desde entonces se ha reconstruido hasta ir mucho más allá, pero aún incluye código de opencode, publicado bajo la licencia MIT —Copyright (c) 2025 opencode—. El texto completo de la licencia MIT se reproduce en los avisos que acompañan a la aplicación.
