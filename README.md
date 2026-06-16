# 🌌 Galaxia Universo — Proyecto Java + Spring Boot

Galaxia romántica interactiva con planeta giratorio, palabras flotantes y mensaje sorpresa.

---

## Requisitos

- Java 17 o superior
- Maven 3.8+
- VS Code con extensión **Spring Boot Extension Pack** (opcional pero recomendado)

---

## Cómo correr el proyecto

### Opción 1 — Terminal

```bash
cd galaxia-universo
mvn spring-boot:run
```

Luego abre tu navegador en: **http://localhost:8080**

### Opción 2 — VS Code

1. Abre la carpeta `galaxia-universo` en VS Code
2. Instala la extensión **Spring Boot Extension Pack**
3. Presiona `F5` o haz clic en **Run > Start Debugging**
4. Abre **http://localhost:8080** en el navegador

---

## Agregar la canción (Cafuné — Micro TDH)

1. Descarga el MP3 de la canción
2. Renómbralo a `cafune.mp3`
3. Colócalo en:
   ```
   src/main/resources/static/audio/cafune.mp3
   ```
4. La canción se reproducirá automáticamente al primer clic en la página

---

## Estructura del proyecto

```
galaxia-universo/
├── pom.xml
├── README.md
└── src/
    └── main/
        ├── java/
        │   └── com/galaxia/
        │       └── GalaxiaApplication.java
        └── resources/
            ├── application.properties
            └── static/
                ├── index.html          ← Toda la galaxia está aquí
                └── audio/
                    └── cafune.mp3      ← Pon tu MP3 aquí
```

---

## Controles

| Acción | Control |
|--------|---------|
| Rotar galaxia | Clic + arrastrar / Toque táctil |
| Acercar / alejar | Scroll del mouse |
| Zoom con botones | Botones **+** y **−** (abajo izquierda) |
| Ver mensaje sorpresa | Botón morado (abajo derecha) |

---

## Personalizar palabras

Edita el array `words` en el `<script>` de `index.html`:

```javascript
const words = [
  'Mi Todo','Te Amo','Mi Cielo', ...
];
```

---

Hecho con 💜 para mi princesa hermosa
