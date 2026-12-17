# 🌐 Cuenca MarketLens: mi página en WordPress y sus plugins

**Estudiante:** Esteban Villa
**Materia:** Software Aplicativo (nocturno)
**Tarea:** 16/12/2026

![Pizarra con la tarea](img/01-pizarra-tarea.jpeg)

---

## 1. 📌 ¿De qué es mi página?

**Cuenca MarketLens** es un **geoportal de negocios y emprendimiento** de la ciudad de Cuenca. La idea es que una persona entre a la página y encuentre información de negocios y emprendimientos de la ciudad, como si fuera un "mapa del mercado" local.

- **Dónde corre:** WordPress local con XAMPP (`localhost/web_curso`).
- **Tema:** Astra.
- **Plantilla:** "Outdoor Adventure", instalada con **Starter Templates**.
- **Cambios que hice en la plantilla:** paleta de colores, tipografía (Outfit & DM Sans) y conservé los datos que ya tenía el sitio (opción *Keep existing data*).

![Elegí la plantilla Outdoor Adventure en Starter Templates](img/02-starter-templates-outdoor-adventure.png)

### ✏️ Edición de la portada con Elementor

Así venía la portada de la plantilla ("Correr un Estilo de Vida"):

![Portada original de la plantilla en Elementor](img/06-elementor-portada-original.png)

Con Elementor cambié el fondo (pestaña **Estilo → Fondo → Imagen**) y puse una imagen propia subida a la Biblioteca de medios:

![Cambiando el fondo del contenedor](img/07-elementor-cambiar-fondo.png)

Resultado final: título **Cuenca MarketLens**, subtítulo **Geoportal Negocios y Emprendimiento**, logo propio y los botones **Suscribirse** y **Obtener más información**.

![Portada final de Cuenca MarketLens](img/08-portada-final-cuenca-marketlens.png)

---

## 2. 🧩 ¿Qué plugins usa mi página?

Starter Templates me sugirió varias funciones. Al inicio venían marcadas SEO (SureRank) y Cookie Consent (SureCookie):

![Funciones sugeridas por Starter Templates](img/03-funciones-sugeridas.png)

Las desmarqué y me quedé solo con los plugins **obligatorios** de la plantilla:

![Plugins que dejé seleccionados](img/04-plugins-seleccionados.png)

| Plugin | ¿Para qué sirve? | Analogía 🏠 |
|---|---|---|
| **Elementor** | Constructor visual: edito la página arrastrando bloques (títulos, botones, imágenes) sin escribir código. | Es como armar la casa con piezas de LEGO. |
| **Ultimate Addons for Elementor (UAE)** | Agrega más widgets y diseños a Elementor (secciones, efectos, plantillas extra). | Son piezas especiales de LEGO que no vienen en la caja básica. |
| **SureForms** | Crea formularios (contacto, suscripción) para que los visitantes me escriban. | Es el buzón de la casa. |

Los tres quedaron instalados y **activos**:

![Plugins activos durante la instalación](img/05-plugins-activos.png)

---

## 3. ⭐ Otro plugin bueno que recomiendo: UpdraftPlus

**UpdraftPlus** es un plugin gratuito para hacer **copias de seguridad (backups)** de WordPress.

- **Qué guarda:** la base de datos (páginas, entradas, usuarios, ajustes) y los archivos (temas, plugins, imágenes).
- **Cómo funciona:** se instala desde *Plugins → Añadir nuevo*, buscas "UpdraftPlus", lo activas y en *Ajustes → Copias de seguridad UpdraftPlus* presionas **"Respaldar ahora"**.
- **Programar copias:** puedes decirle que haga respaldos automáticos (diario, semanal) y que los mande a Google Drive, Dropbox o correo.
- **Restaurar:** si algo se daña, con un clic en **"Restaurar"** vuelves a la versión anterior.

**¿Por qué es bueno para mi página?** Porque si un plugin o una actualización rompe Cuenca MarketLens, no pierdo mi trabajo. 💾 Es como tener una **foto de la casa antes de remodelar**: si algo sale mal, la dejas igual que antes.

---

## 4. 🔐 Seguridad en plugins

### ¿Cuáles plugins ayudan a la seguridad?

| Plugin | Qué hace |
|---|---|
| **Wordfence Security** | Firewall y escáner de malware. Bloquea ataques y avisa si un archivo fue modificado. |
| **Solid Security (antes iThemes Security)** | Refuerza el login, bloquea IPs sospechosas y detecta cambios en archivos. |
| **Limit Login Attempts Reloaded** | Bloquea a quien falla muchas veces la contraseña (evita ataques de fuerza bruta). |
| **WP 2FA / Two-Factor** | Agrega verificación en dos pasos al iniciar sesión. |

### ¿Cómo mantener seguros los plugins?

1. 📥 **Descargar solo del sitio oficial** (wordpress.org o la página del autor). Nunca plugins "pirata" o *nulled*: suelen traer virus.
2. 🔄 **Actualizar siempre** WordPress, el tema y los plugins. Las actualizaciones corrigen fallos de seguridad.
3. 🗑️ **Borrar los plugins que no uso.** Un plugin desactivado sigue siendo una puerta si tiene un fallo. Por eso no instalé SureRank ni SureCookie.
4. ⭐ **Revisar antes de instalar:** número de instalaciones, valoraciones y fecha de la última actualización.
5. 👤 **Contraseñas fuertes** y no usar "admin" como usuario.
6. 💾 **Hacer un respaldo antes de actualizar** un plugin, por si algo falla.

> 🏠 Analogía: cada plugin es una puerta nueva en la casa. Mientras más puertas, más cerraduras debes cuidar.

---

## 5. 💾 Resguardo de datos en WordPress

Un sitio WordPress tiene **dos partes** que hay que respaldar:

| Parte | Qué contiene | Dónde está (XAMPP) |
|---|---|---|
| **Base de datos (MySQL)** | Textos de páginas, entradas, usuarios, ajustes, configuración de plugins. | En phpMyAdmin (`localhost/phpmyadmin`), base del sitio `web_curso`. |
| **Archivos** | Temas, plugins, imágenes subidas y `wp-config.php`. | `C:\xampp\htdocs\web_curso` (sobre todo `wp-content`). |

### Formas de respaldar

**A) Con un plugin (fácil):** UpdraftPlus, All-in-One WP Migration o Duplicator. Hacen copia de base de datos + archivos en un solo paso.

**B) Manual (sin plugins):**
1. Entrar a `localhost/phpmyadmin` → seleccionar la base de datos del sitio → pestaña **Exportar** → formato **SQL** → **Continuar**. Se descarga un archivo `.sql`.
2. Copiar la carpeta `C:\xampp\htdocs\web_curso` a otro lugar (USB, nube).

### Cómo restaurar
1. En phpMyAdmin crear (o vaciar) la base de datos → pestaña **Importar** → elegir el `.sql`.
2. Volver a pegar la carpeta `web_curso` en `htdocs`.

### Buenas prácticas ✅
- Regla **3-2-1**: 3 copias, en 2 lugares distintos, 1 fuera de la computadora (nube).
- Respaldar **antes** de actualizar o instalar plugins.
- Probar de vez en cuando que la copia sí se puede restaurar.

---

## 📝 Conclusión

Con WordPress, Astra y Starter Templates pude crear la base de **Cuenca MarketLens** rápido, y con **Elementor** la personalicé sin escribir código. Aprendí que cada plugin agrega funciones pero también riesgos, así que hay que instalar solo los necesarios, mantenerlos actualizados y tener siempre un **respaldo** de la base de datos y de los archivos.
