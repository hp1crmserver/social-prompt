# Prompt Studio Social v2.0

Herramienta web para diseñar, estructurar y optimizar prompts destinados a crear contenido para redes sociales. Combina una descripción libre con variables guiadas que se adaptan al formato seleccionado y ajusta las instrucciones al motor de IA de destino.

**Versión:** 2.0  
**Tipo:** aplicación web estática (HTML, CSS y JavaScript).  
**Repositorio:** https://github.com/hp1crmserver/social-prompt

## Novedades de la versión 2.0

- **21 tipos de contenido** con variables específicas y paneles dinámicos.
- **Separación entre formato y motor de IA:** el formato determina el entregable y sus variables; el motor solo adapta sintaxis y recomendaciones técnicas. Seleccionar un motor de video no transforma una infografía en un Reel.
- **Interfaz responsive** para escritorio, tablet y móvil, con tarjetas plegables y controles reorganizados.
- **12 relaciones de aspecto** preconfiguradas y dimensiones personalizadas.
- Sugerencias de formato y tamaño para Instagram, TikTok, Facebook, LinkedIn, YouTube, Pinterest y X.
- Catálogo ampliado de motores de texto, imagen, video, voz, audio y música, con opción de motor personalizado.
- Gestión de proyectos locales: nuevo proyecto, selección, autoguardado del navegador e importación/exportación JSON.
- Exportación del prompt en TXT y JSON, copia al portapapeles y traducción al inglés.
- Temas claro, oscuro y sistema.

## Tipos de contenido

1. Imagen para feed
2. Carrusel
3. Infografía
4. Reel / TikTok / Short
5. Historia / Story
6. Guion técnico / storyboard
7. Post de texto / copy
8. Anuncio publicitario
9. Miniatura de YouTube
10. Pin de Pinterest
11. Portada / banner / cabecera
12. Afiche / flyer / evento
13. Documento / carrusel PDF
14. Frase / cita gráfica
15. Testimonio / caso de éxito
16. UGC / video de creador
17. Promoción de live / transmisión
18. Video largo / YouTube
19. Presentación de producto / servicio
20. Clip de podcast / entrevista
21. Audio / música / jingle social

Al seleccionar un formato, la aplicación muestra únicamente las variables correspondientes. Solo las variables completadas se incorporan al prompt.

## Tamaños visuales

| Relación | Dimensiones de referencia | Uso habitual |
|---|---:|---|
| 9:16 | 1080 × 1920 px | Reels, Stories, TikTok, Shorts |
| 4:5 | 1080 × 1350 px | Feed vertical |
| 3:4 | 1080 × 1440 px | Feed e infografías |
| 2:3 | 1000 × 1500 px | Pines verticales |
| 1:1 | 1080 × 1080 px | Feed cuadrado |
| 16:9 | 1920 × 1080 px | Video horizontal y miniaturas |
| 1.91:1 | 1200 × 628 px | Creatividades horizontales |
| 4:3 | 1200 × 900 px | Contenido horizontal |
| 3:2 | 1200 × 800 px | Fotografía horizontal |
| 5:4 | 1500 × 1200 px | Horizontal compacto |
| 2:1 | 1600 × 800 px | Banner panorámico |
| 3:1 | 1800 × 600 px | Cabeceras y banners |

También se pueden definir dimensiones personalizadas. Los presets son referencias de producción: confirma siempre las restricciones, recortes y zonas seguras de cada ubicación antes de publicar o pautar.

Referencias:
- [YouTube Help — Video resolution and aspect ratios](https://support.google.com/youtube/answer/6375112)
- [Pinterest Create — Content creation and Pin sizes](https://create.pinterest.com/product-features/how-to-create-pins/)

## Uso

1. Abre `index.html` en un navegador moderno.
2. Escribe la idea o brief.
3. Selecciona la red social, el tipo de contenido y el motor de IA.
4. Completa las variables específicas del formato.
5. Configura tamaño visual, idioma, tono, audiencia, objetivo y requisitos adicionales.
6. Pulsa **Generar prompt optimizado**.
7. Copia el resultado o descárgalo en TXT o JSON.

La traducción al inglés requiere conexión a Internet.

## Publicar con GitHub Pages

La aplicación no requiere Node.js, dependencias, compilación, base de datos ni backend.

1. Sube el archivo de la aplicación a la raíz del repositorio con el nombre **`index.html`**.
2. Conserva `README.md` y, si está disponible, `CHANGELOG.md` en la raíz.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/(root)`; guarda los cambios.
6. Cuando GitHub termine la publicación, la URL aparecerá en esa misma sección.

**Repositorio:** [github.com/hp1crmserver/social-prompt](https://github.com/hp1crmserver/social-prompt)

**URL prevista de GitHub Pages:** [hp1crmserver.github.io/social-prompt](https://hp1crmserver.github.io/social-prompt/) (disponible cuando Pages esté activado y `index.html` esté publicado).

## Proyectos y almacenamiento

- Los borradores se guardan en `localStorage` del navegador y quedan asociados al origen desde el que se abre la aplicación.
- Para trasladar proyectos entre navegadores o equipos, utiliza las opciones de guardar y abrir proyecto JSON.
- La aplicación intenta conservar campos y variables reconocibles al importar proyectos de versiones anteriores.
- El selector nativo de guardado depende del navegador. Si no está disponible, se descarga el JSON para guardarlo manualmente.

## Traducción y privacidad

La traducción al inglés utiliza un servicio externo (MyMemory) y requiere Internet. Al solicitarla, el texto del prompt se envía a ese servicio. No incluyas contraseñas, datos personales sensibles, información confidencial de clientes ni secretos comerciales.

La aplicación no envía los briefs a un backend propio. Los proyectos se almacenan localmente en el navegador y pueden exportarse como JSON. El acceso al portapapeles y al selector nativo de archivos depende de los permisos y de la compatibilidad del navegador.

## Motores de IA

El catálogo incluye asistentes de texto, generadores y editores de imágenes, generadores de video, herramientas de voz/audio/música y una opción de motor personalizado. Es una selección amplia, no una garantía de exhaustividad ni de disponibilidad comercial en todos los países. Los nombres y capacidades de los modelos pueden cambiar.

## Estructura prevista

```text
social-prompt/
├── index.html       # Aplicación completa
├── README.md        # Documentación y guía de despliegue
├── CHANGELOG.md     # Historial de versiones
└── .nojekyll        # Opcional para GitHub Pages
```

## Alcance

Prompt Studio Social estructura instrucciones para otros motores de IA. **No genera imágenes, videos, audio ni publicaciones directamente**, y no publica contenido en redes sociales. El prompt se copia al motor de destino para su ejecución.
