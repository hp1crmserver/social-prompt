# Historial de versiones — Prompt Studio Social

## v2.0 — 25 de diciembre de 2026

### Arquitectura de formatos y variables
- Reorganización del constructor para separar la selección del formato de la selección del motor de IA.
- 21 formatos de contenido, cada uno con un esquema independiente de variables.
- Variables específicas para infografías, carruseles, Reels, Stories, guiones técnicos, anuncios, miniaturas, Pinterest, banners, flyers, documentos PDF, citas gráficas, testimonios, UGC, lives, videos largos, productos, clips de podcast y audio social.
- Correspondencia de formatos basada en claves explícitas; elimina dependencias de índices de opciones.
- Migración y normalización de variables provenientes de proyectos anteriores.

### Responsive y tamaños
- Ajustes de layout para escritorio, tablet y móvil.
- Mejoras en tarjetas plegables, controles, modales, campos y botones en pantallas pequeñas.
- 12 presets de relación de aspecto con dimensiones de referencia.
- Tamaños personalizados hasta 20 000 × 20 000 px.
- Sugerencias contextuales por red social y tipo de contenido.

### Motores, proyectos y exportación
- Catálogo agrupado de motores de texto, imagen, video y audio, más opción de motor personalizado.
- Instrucciones adaptadas al motor sin cambiar el formato principal seleccionado.
- Proyectos locales, autoguardado, importación y exportación JSON.
- Exportación del prompt en TXT y JSON; copia al portapapeles y traducción al inglés.
- Mejor tolerancia a navegadores con almacenamiento local restringido.

### GitHub Pages
- Entrega como aplicación estática de un solo archivo.
- Documentación de despliegue en GitHub Pages y notas de privacidad.

## v1.5
- Botón de limpieza en la cabecera.
- Corrección del mapeo entre tipo de contenido y grupo de variables.
- Variables diferenciadas por formato para evitar que una infografía herede campos de video.

## v1.4.1
- Formulario inicial limpio y selectores sin preselección.
- Audiencia personalizada mediante opción «Otro».
- Inclusión de fuentes de información en imagen, copy o ambos.
- Exportación del prompt en JSON.
- Botón «Nuevo Proyecto» y número de versión en la cabecera.

## v1.4
- Ventana emergente de variables guiadas por tipo de contenido.
- Corrección del botón «Limpiar campos».
- Conservación de variables específicas dentro de cada proyecto.

## v1.3
- Simplificación de la cabecera y redistribución de los controles.
- Organización visual del flujo de trabajo y ajustes responsive.

## v1.2
- Botón de generación fuera de las tarjetas plegables.
- Mejora del tema claro y de sus contrastes.
- Guardado local con descarga alternativa cuando el selector de carpetas no está disponible.

## v1.1
- Modos claro, oscuro y sistema.
- Tarjetas colapsables.
- Objetivo de campaña, extensión del copy e idioma final.
- Gestión de proyectos y ampliación del catálogo de motores de IA.

## v1.0
- Primera versión del constructor de prompts para contenido social.
- Texto libre y variables guiadas.
- Selección de red social, formato, estilo creativo y motor de IA.
- Generación, copia, descarga TXT y traducción al inglés.
