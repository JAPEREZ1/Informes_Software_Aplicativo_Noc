# Paisajes en Ecuador — Documentación del sitio en WordPress

## 1. ¿De qué trata la página?

**Paisajes en Ecuador** es un sitio informativo y visual armado en WordPress que presenta destinos de montaña y páramo de la sierra ecuatoriana. Su contenido se centra en tres volcanes nevados (**Chimborazo**, **Cotopaxi** y **Cayambe**) y en el **Parque Nacional Cajas**.

El sitio está organizado en cuatro páginas:

- **Inicio:** Portada principal (*Paisajes en Ecuador*), cuatro tarjetas de presentación para los tres volcanes y el Parque Nacional Cajas, y un bloque de cierre con acceso a contacto.
- **Sobre el proyecto:** Descripción del objetivo del sitio y su enfoque en el recorrido responsable por zonas de altura.
- **Rutas:** Fichas descriptivas de cada destino con altura, paisaje y recomendaciones básicas de equipo y clima.
- **Contacto:** Formulario de consulta y datos de referencia ubicados en Cuenca, Azuay, Ecuador.

## 2. ¿Qué plugin usa?

El sitio utiliza **Elementor**, un maquetador visual (*page builder*) para WordPress que permite editar títulos, párrafos, botones, imágenes y secciones completas directamente sobre la vista previa mediante bloques de arrastrar y soltar, sin necesidad de escribir HTML o CSS a mano.

En este proyecto, Elementor se empleó para adaptar una plantilla multipágina (portada, página informativa, página de rutas y página de contacto) con encabezados ilustrados de montaña y botones enlazados entre secciones.

Lista de plugins instalados en el sitio (Elementor, Modula, SureForms, Astra, UAE, entre otros), vista desde el panel de WordPress:

![Plugins instalados en el panel de WordPress](imagenes/plugins-instalados.png)

## 3. Otro plugin recomendado: Modula

**Modula** es un plugin gratuito de galerías fotográficas para WordPress que encaja muy bien en un sitio de paisajes.

- **Por qué aporta valor:** Permite ordenar fotografías de los volcanes y las lagunas del Cajas en cuadrículas a medida arrastrando cada imagen desde el panel.
- **Funciones útiles en su versión gratuita:** Incluye vista ampliada (*lightbox*) para ver las fotos en pantalla grande, efectos suaves al pasar el cursor y carga diferida (*lazy loading*) para que las imágenes pesadas no frenen la carga inicial de la página.
- **Alternativa complementaria:** Si el formulario de la página de contacto necesita antispam y edición visual sencilla, se puede sumar **WPForms Lite** (o **Forminator** si se desea guardar los mensajes dentro del panel de WordPress).

## 4. Seguridad en plugins: ¿cuáles usar y cómo aplicarlos?

Los plugins desactualizados o de origen dudoso son una de las vías más comunes de fallo en WordPress. Conviene combinar herramientas reconocidas con buenas prácticas de mantenimiento.

### Plugins de seguridad recomendados

- **Wordfence Security:** Incluye cortafuegos de aplicaciones web (*WAF*), escáner de archivos alterados o código malicioso, bloqueo de intentos repetidos de inicio de sesión y autenticación en dos pasos (*2FA*).
- **Solid Security (antes iThemes Security):** Refuerza la configuración básica del sitio, aplica contraseñas seguras, limita intentos de acceso fallidos y registra cambios relevantes en cuentas administrativas.

### Cómo configurar y mantener la seguridad

1. **Instalar solo desde fuentes oficiales:** Descargar plugins únicamente desde el repositorio oficial de WordPress.org o el sitio del desarrollador, evitando copias modificadas (*nulled*).
2. **Revisar mantenimiento antes de instalar:** Comprobar fecha de última actualización, compatibilidad con la versión instalada de WordPress y número de instalaciones activas.
3. **Reducir la superficie de ataque:** Desactivar y eliminar cualquier plugin que no se esté utilizando en lugar de dejarlo instalado en pausa.
4. **Activar actualizaciones y 2FA:** Mantener al día el núcleo de WordPress, el tema y los plugins, y exigir autenticación en dos pasos para usuarios administradores.
5. **Aplicar mínimo privilegio:** Asignar el rol de administrador únicamente a quien gestiona el sitio y usar roles más limitados (como Editor o Autor) para quienes solo suben contenido.

## 5. Resguardo de datos en WordPress

Un sitio en WordPress guarda su información en dos partes que deben respaldarse juntas: los **archivos del sitio** (carpeta `wp-content` con imágenes, temas y plugins, además de `wp-config.php`) y la **base de datos MySQL/MariaDB** (páginas, textos de Elementor, menús y ajustes).

### Cómo hacer copias de seguridad confiables

- **Plugin especializado (UpdraftPlus):** Permite programar copias automáticas separadas para archivos y base de datos, enviarlas fuera del servidor (por ejemplo a Google Drive o almacenamiento en la nube) y restaurarlas desde el panel de WordPress.
- **Respaldo manual o desde el hosting:** Exportar la base de datos desde phpMyAdmin (o con `wp db export` mediante WP-CLI) y comprimir la carpeta `wp-content` junto con `wp-config.php`.
- **Regla práctica 3-2-1:** Conservar tres copias de los datos en dos soportes distintos, manteniendo al menos una fuera del mismo servidor donde corre la web.
- **Probar la restauración:** Verificar de vez en cuando que el respaldo realmente se puede restaurar en un entorno de prueba, especialmente antes de actualizar Elementor o WordPress.

## 6. Capturas del sitio

Capturas tomadas desde el editor de Elementor, organizadas por cada una de las cuatro páginas del sitio.

### Inicio

Portada principal con el título *Paisajes en Ecuador* y el botón **Examinar**:

![Portada de la página de inicio](imagenes/home-1-portada.png)

Sección del Parque Nacional Cajas con su descripción e imagen:

![Sección Parque Nacional Cajas](imagenes/home-2-cajas.png)

Bloque de cierre *¿Listo para explorar?* con acceso a contacto:

![Cierre de la página de inicio](imagenes/home-3-cierre.png)

### Sobre el proyecto

Encabezado *Sobre el proyecto* y el bloque *Nuestro objetivo*:

![Sobre el proyecto y objetivo](imagenes/conocenos-1-objetivo.png)

Bloque *¿Tienes sugerencias?* con el botón **Escríbenos**:

![Sección de sugerencias](imagenes/conocenos-2-sugerencias.png)

### Rutas

Portada de la página de rutas y la ficha del *Volcán Chimborazo*:

![Portada de rutas y Chimborazo](imagenes/rutas-1-chimborazo.png)

Fichas del *Volcán Cotopaxi* y el *Parque Nacional Cajas*:

![Rutas: Cotopaxi y Cajas](imagenes/rutas-2-cotopaxi-cajas.png)

Bloque de cierre *¿Dudas con tu ruta?* con el botón **Preguntar**:

![Cierre de la página de rutas](imagenes/rutas-3-dudas.png)

### Contacto

Portada de la página de contacto con el formulario y los datos:

![Portada de contacto](imagenes/contacto-1-portada.png)

Formulario *Escríbenos* e información de contacto (correo, teléfono, dirección y redes):

![Formulario e información de contacto](imagenes/contacto-2-formulario.png)
