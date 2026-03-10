# 🎬 NewsMX TV

Portal de noticias digitales con más de 30 años de experiencia en periodismo digital.

## 🚀 Tecnologías

- **Astro v5.17.1** — Framework SSG/SSR
- **Tailwind CSS v4** — Estilos utilitarios
- **@astrojs/cloudflare** — Adaptador para despliegue en Cloudflare
- **Font Awesome 6.4.0** — Iconografía (CDN)
- **Web Speech API** — Reconocimiento de voz y síntesis de voz

## 📁 Estructura del Proyecto

```text
NewsMx/
├── public/
│   └── img/
├── src/
│   ├── actions/
│   │   ├── get-news.action.ts
│   │   └── index.ts
│   ├── assets/
│   │   ├── images/
│   │   └── pdfs/
│   ├── componentes/
│   │   ├── AnuncioArtisticas.astro
│   │   ├── AnuncioForsetti.astro
│   │   ├── Card.astro
│   │   ├── Chatbot.astro          ← Chatbot inteligente
│   │   ├── EquipoTrabajo.astro
│   │   ├── NavBar.astro
│   │   ├── SocialMedia.astro
│   │   ├── inicio/
│   │   │   └── BannerInicio.astro
│   │   └── reportajes/
│   │       ├── destacados/
│   │       │   └── CarruselDestacados.astro
│   │       └── especiales/
│   │           ├── CardEspeciales.astro
│   │           ├── CarouselEspeciales.astro
│   │           └── SectionEspeciales.astro
│   ├── layouts/
│   │   └── LayoutBase.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── anunciate.astro
│   │   ├── login.astro
│   │   ├── nosotros.astro
│   │   ├── podcats.astro
│   │   ├── privacidad.astro
│   │   ├── programacion.astro
│   │   ├── revista.astro
│   │   ├── admin/
│   │   └── noticias/
│   └── styles/
│       ├── global.css
│       └── styles.css
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── wrangler.jsonc
```

## 🧞 Comandos

| Comando              | Acción                                          |
| :------------------- | :---------------------------------------------- |
| `npm install`        | Instala dependencias                            |
| `npm run dev`        | Inicia servidor local en `localhost:4321`        |
| `npm run build`      | Construye el sitio para producción en `./dist/`  |
| `npm run preview`    | Vista previa de la build antes de desplegar      |
| `npm run astro ...`  | Ejecuta comandos CLI como `astro add`, `astro check` |

---

## Chatbot - Ingenieria Completa

Esta seccion documenta el chatbot como producto de software: arquitectura, estados, flujos de datos, motor de voz, i18n, UI y puntos de extension. El objetivo es que cualquier desarrollador pueda mantenerlo o evolucionarlo sin depender de contexto oral.

### 1. Integracion en la pagina

- Punto de uso: `src/pages/index.astro`
- Import: `import Chatbot from "@/componentes/Chatbot.astro";`
- Render: `<Chatbot />` al cierre del contenido principal
- Comportamiento visual: aunque el render ocurre al final del markup, el chatbot se muestra flotante por `position: fixed`, por encima del resto de la home.

### 2. Componente fuente unico

- Archivo: `src/componentes/Chatbot.astro`
- Patrón: componente autocontenido (template + script + style en el mismo archivo)
- Ventaja: despliegue simple y sin dependencias adicionales de estado global
- Tradeoff: archivo grande; cuando crezca conviene dividir en modulos (`i18n`, `speech`, `ui-render`, `styles`)

### 3. Capas internas del chatbot

El componente se organiza en 3 capas:

1. Capa de presentacion (HTML)
- Estructura base: `.chatbot-wrapper > .chatbot-container`
- Header: marca SVG, subtitulo, controles (idioma, sonido, minimizar)
- Body: historial de mensajes y tarjeta de bienvenida
- Quick actions: accesos directos a acciones frecuentes
- Input area: microfono, campo texto, boton enviar

2. Capa de logica conversacional (JavaScript)
- Estado de UI y de voz
- Render dinamico de tarjetas/menu/mensajes
- Router de intenciones por palabras clave
- Integracion con SpeechRecognition y SpeechSynthesis

3. Capa de estilo (CSS)
- Variables de diseno (paleta aguamarina)
- Sistema visual de cards, botones, burbujas y layouts
- Responsive para mobile y desktop

### 4. Branding y diseno visual actual

Estado visual vigente:

- Tema principal: verde aguamarina
- Sin modo oscuro (eliminado)
- Sin emojis en textos del chatbot
- Header con isotipo SVG elegante integrado en el propio componente

Variables principales:

- `--primary: #1aa79b`
- `--primary-light: #2fc4b7`
- `--primary-dark: #117d74`
- `--secondary: #0a8f85`
- `--accent: #25d366`
- `--bg-soft: #eefaf8`

Tipografias:

- Titulares: `Sora`
- Texto UI: `Nunito Sans`

### 5. Modelo de estado

Variables de estado relevantes:

- `currentLang`: idioma activo (`es`, `en`, `fr`)
- `currentMenu`: menu activo (`main`, `categorias`, `destacadas`, `contacto`)
- `soundEnabled`: habilita/deshabilita sintesis de voz
- `isListening`: indica si el reconocimiento de voz esta activo
- `recognition`: instancia de `SpeechRecognition`
- `synthesis`: instancia de `window.speechSynthesis`
- `currentVoice`: voz seleccionada para lectura
- `finalTranscript`: texto reconocido por voz
- `firstTimeSpeaking`: evita repetir auto-locucion inicial
- `assistantStarted`: define si el asistente ya inicio formalmente

### 6. Flujo de inicio y ciclo de vida

1. `DOMContentLoaded`
- Ejecuta `initChat()` y `initSpeech()`.

2. `initChat()`
- Registra listeners de botones y eventos de teclado.
- Conecta: enviar, quick actions, idioma, sonido, voz y minimizar.

3. `startAssistant()`
- Cambia `assistantStarted` a `true`.
- Oculta boton inicial.
- Llama `showWelcome()`.

4. `showWelcome()`
- Limpia el body de chat.
- Inserta tarjeta de bienvenida traducida.
- Opcionalmente reproduce bienvenida por voz.
- Encola `showMainMenu()`.

### 7. Motor de render de mensajes

Funcion central: `addMessage(content, sender, messageId?)`

- Si `sender` es `bot`:
    - Inyecta HTML de respuesta.
    - Agrega boton de replay por mensaje.
    - Extrae texto plano (`extractTextFromHTML`) para speech.
- Si `sender` es `user`:
    - Renderiza burbuja del usuario sin replay.
- En ambos casos:
    - Hace append al historial.
    - Autoscroll al ultimo mensaje.

### 8. Logica conversacional (NLP por reglas)

Funcion principal: `processMessage(message)`

Estrategia:

- Normaliza a minusculas.
- Evalua intenciones por `includes()` de palabras clave multilenguaje.
- Rutea a vistas/acciones:
    - saludo -> respuesta + menu
    - categorias -> `showCategories()`
    - destacadas -> `showFeaturedNews()`
    - contacto -> `showContact()`
    - limpiar -> `clearChat()`
    - menu -> `showMainMenu()`
    - gracias/despedida -> respuesta contextual
- Fallback inteligente:
    - Busca match contra nombres de categoria.
    - Si no hay match, respuesta default + retorno a menu.

Nota tecnica:

- Es un NLP deterministico basado en reglas, rapido y predecible.
- No depende de IA externa ni de servicios de terceros.

### 9. Menus y contenido estructurado

Fuentes de datos internas:

- `CATEGORIAS[]`: nombre, icono y URL destino
- `NOTICIAS_DESTACADAS[]`: titulo, categoria y URL

Funciones de vista:

- `showMainMenu()`
- `showCategories()`
- `showCategoryNews(categoryName)`
- `showFeaturedNews()`
- `showContact()`

Patron de composicion:

- Cada funcion arma HTML con plantillas literales.
- El render siempre entra por `addMessage()`.
- La navegacion se siente conversacional, pero internamente son "vistas" reutilizables.

### 10. Internacionalizacion (i18n)

Estructura:

- Diccionario `TRANSLATIONS` por idioma.
- Helper `t(key)` con fallback a espanol.
- `setLanguage(lang)` actualiza en caliente:
    - placeholder
    - subtitulo
    - etiquetas de quick actions
    - configuracion de voz

Idiomas soportados:

- Espanol
- Ingles
- Frances

Cobertura de traduccion:

- Textos de bienvenida
- Menus y etiquetas
- Mensajes de voz y de error
- Respuestas conversacionales
- Placeholders y ayudas de UI

### 11. Motor de voz

1. Sintesis (Text-To-Speech)

- API: `window.speechSynthesis`
- Funcion: `speakText(text, callback?)`
- Ajustes:
    - idioma por `t('speechLang')`
    - `rate`, `pitch`, `volume`
    - voz preferente segun idioma disponible

2. Reconocimiento (Speech-To-Text)

- API: `SpeechRecognition`/`webkitSpeechRecognition`
- Inicio: `startVoiceRecognition()`
- Cierre: `stopVoiceRecognition()`
- Flujo:
    - escucha una frase
    - inyecta transcript al input
    - dispara `handleSendMessage()` automaticamente

Manejo de errores contemplado:

- no-speech
- audio-capture
- not-allowed
- navegador sin soporte

### 12. Controles de interfaz

- Idioma: dropdown con 3 opciones
- Sonido: alterna lectura de respuestas
- Minimizar: colapsa body/acciones/input, dejando header visible
- Voz: inicia y detiene captura por microfono

No existe control de tema oscuro en la version actual.

### 13. Responsive y comportamiento en dispositivos

- Desktop:
    - Ancho fijo aproximado de 450px
    - Esquina inferior derecha
- Mobile (`max-width: 480px`):
    - ancho completo
    - altura maxima 90vh
    - disposicion adaptada para tactil

### 14. Datos de contacto operativos

- WhatsApp: `5215570062316`
- Email: `direccion@newsmxtv.com.mx`
- Ubicacion: `Ecatepec de Morelos, Mexico`
- Mensaje institucional: `+30 colaboradores`

### 15. Seguridad y alcance funcional

- El chatbot no escribe en base de datos.
- El procesamiento es local en cliente (browser).
- No ejecuta codigo remoto ni evalua input como script.
- El input del usuario se interpreta solo como texto para reglas de intencion.

### 16. Puntos de extension recomendados

1. Separar el componente en modulos
- `chatbot.i18n.ts`
- `chatbot.speech.ts`
- `chatbot.renderer.ts`
- `chatbot.css`

2. Migrar plantillas HTML dinamicas a funciones de fabrica
- Facilita test unitarios y reduce repeticion

3. Externalizar `CATEGORIAS` y `NOTICIAS_DESTACADAS`
- Permite alimentar el chatbot desde CMS/API

4. Agregar analitica de interacciones
- eventos por intencion y por boton rapido

5. Mejorar accesibilidad
- navegacion de teclado reforzada
- `aria-live` para mensajes entrantes
- etiquetas ARIA en botones iconograficos

### 17. Resumen tecnico ejecutivo

El chatbot de NewsMX TV es un asistente conversacional front-end, deterministico y multilingue, implementado en Astro como componente autocontenido. Combina UI conversacional, menu guiado, reconocimiento/sintesis de voz y traducciones en tiempo real sin depender de servicios externos de IA. Su arquitectura actual prioriza velocidad de iteracion y experiencia de usuario, y esta lista para modularizacion cuando el dominio funcional crezca.
