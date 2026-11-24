# Ficha comparativa: herramientas de generación de documentación  
## Álvaro Rodrigo Morales

## 1. Resumen

| Herramienta | Lenguaje principal | Enfoque | Licencia |
|---|---|---|---|
| **Javadoc** | Java | Documentación de API a partir de comentarios `/** */` | Incluida en el JDK (GPL con classpath exception) |
| **JSDoc** | JavaScript | Documentación de API a partir de comentarios `/** */` | Apache 2.0 |
| **Sphinx** | Python (multilenguaje con extensiones) | Documentación completa de proyecto (manuales, guías, API) | BSD |
| **Doxygen** | C/C++ (y Java, Python, PHP, C#, etc.) | Documentación de código y diagramas de clases | GPL |
| **MkDocs** | Independiente del lenguaje | Sitios de documentación a partir de archivos Markdown | BSD |

## 2. Comparativa por criterios

### Facilidad de uso

| Herramienta | Valoración | Comentario |
|---|---|---|
| Javadoc | ⭐⭐⭐⭐⭐ | Viene con el JDK; basta ejecutar `javadoc` o usar el IDE. |
| JSDoc | ⭐⭐⭐⭐ | Se instala con npm y se ejecuta con un solo comando; los comentarios usan etiquetas sencillas (`@param`, `@returns`). |
| Sphinx | ⭐⭐⭐ | `sphinx-quickstart` genera la estructura, pero hay que aprender reStructuredText y configurar `conf.py`. |
| Doxygen | ⭐⭐⭐ | Cuenta con asistente gráfico (Doxywizard), pero el archivo `Doxyfile` tiene cientos de opciones. |
| MkDocs | ⭐⭐⭐⭐⭐ | Se escribe en Markdown y se configura con un único `mkdocs.yml`; `mkdocs serve` da vista previa en vivo. |

### Integración con proyectos

| Herramienta | Integración |
|---|---|
| Javadoc | Integración nativa con Maven (`maven-javadoc-plugin`), Gradle y los IDE (IntelliJ, Eclipse, NetBeans). |
| JSDoc | Se integra mediante scripts de npm y es habitual en pipelines de CI. Admite plantillas y plugins. |
| Sphinx | Extensiones como `autodoc` extraen la documentación de los docstrings de Python. Se despliega en Read the Docs y se integra con CI. |
| Doxygen | Se integra con CMake, Make y CI. Analiza muchos lenguajes y genera diagramas con Graphviz. |
| MkDocs | No extrae documentación del código por sí solo (para eso existe el plugin `mkdocstrings`). Se despliega fácilmente en GitHub Pages con `mkdocs gh-deploy`. |

### Formatos de salida

| Herramienta | HTML | PDF | Markdown | Otros |
|---|---|---|---|---|
| Javadoc | ✅ (nativo) | ⚠️ Solo con doclets de terceros | ⚠️ Solo como sintaxis en los comentarios (desde JDK 23); no como salida | — |
| JSDoc | ✅ (nativo) | ❌ Requiere herramientas externas | ⚠️ Con plugins (por ejemplo, `jsdoc-to-markdown`) | JSON |
| Sphinx | ✅ | ✅ (vía LaTeX) | ⚠️ Admite Markdown como entrada con MyST; como salida, con extensiones | ePub, man pages, texto plano |
| Doxygen | ✅ | ✅ (vía LaTeX) | ⚠️ Lo acepta como entrada; la salida es limitada | RTF, man pages, XML, DocBook |
| MkDocs | ✅ (sitio estático) | ⚠️ Con plugins (`mkdocs-with-pdf`) | ✅ (las fuentes ya son Markdown) | — |

### Comunidad

| Herramienta | Madurez y comunidad |
|---|---|
| Javadoc | Estándar de facto en Java desde hace décadas. Documentación oficial de Oracle y presencia en todos los proyectos Java. |
| JSDoc | Muy extendida en el ecosistema JavaScript, aunque TypeScript ha impulsado alternativas como TypeDoc. |
| Sphinx | Comunidad grande en Python; es la base de la documentación oficial de Python y de muchas librerías. |
| Doxygen | Veterana y muy usada en C/C++; abundantes ejemplos y foros. |
| MkDocs | Comunidad activa y creciente, con muchos temas y plugins (por ejemplo, Material for MkDocs). |

### Curva de aprendizaje

| Herramienta | Curva | Motivo |
|---|---|---|
| Javadoc | 🟢 Baja | Etiquetas simples, comando único y soporte de los IDE. |
| JSDoc | 🟢 Baja | Sintaxis parecida a Javadoc. |
| Sphinx | 🟠 Media-alta | Requiere aprender reStructuredText (o MyST), directivas y configuración. |
| Doxygen | 🟠 Media | Es fácil empezar, pero ajustar la configuración y la salida lleva tiempo. |
| MkDocs | 🟢 Baja | Solo hace falta saber Markdown y un archivo YAML. |

## 3. Ventajas e inconvenientes

| Herramienta | Ventajas | Inconvenientes |
|---|---|---|
| **Javadoc** | Estándar en Java, sin instalación adicional, integrado en IDE | Casi limitado a Java; el diseño HTML es poco flexible; sin PDF nativo |
| **JSDoc** | Sencillo, personalizable con plantillas | Solo JavaScript; sin PDF; el aspecto por defecto es básico |
| **Sphinx** | Muy potente, múltiples formatos, ideal para documentación extensa | Mayor complejidad inicial; reStructuredText poco intuitivo |
| **Doxygen** | Multilenguaje, genera diagramas, buen soporte para C/C++ | Configuración extensa; el aspecto por defecto resulta anticuado |
| **MkDocs** | Muy fácil, vista previa en vivo, despliegue sencillo | No genera documentación de API por sí solo; PDF limitado |

## 4. Conclusión y recomendación según el caso

- **Proyecto Java:** Javadoc.
- **Proyecto JavaScript:** JSDoc.
- **Documentación extensa o proyecto Python, con salida en PDF:** Sphinx.
- **Proyecto en C/C++ o con varios lenguajes:** Doxygen.
- **Manual o guía de usuario sencilla en Markdown, publicada como web:** MkDocs.

No existe una herramienta mejor en términos absolutos: la elección depende del lenguaje del proyecto, del formato de salida que se necesite y del tiempo que se quiera dedicar a configurarla.