# 🎓 Raffler Preescolar — Revelación de Grado 2026-2027

Herramienta para realizar **rifas y asignaciones aleatorias** entre los **5 grupos de maestras de preescolar**, diseñada para garantizar un proceso **rápido, justo y transparente**.

Grupos del ciclo escolar **2026-2027**: **1A · 2A · 2B · 3A · 3B**

---

## 📦 ¿Qué hay en este repositorio hoy?

Este repo arranca con los insumos de la **revelación de grado**: las tarjetas de cada grupo y un código QR por tarjeta para compartirlas al instante.

```
raffler-preescolar/
├── imagenes/                 # Tarjetas "Revelación de Grado" (1 por grupo)
│   ├── revelacion-1A.jpeg
│   ├── revelacion-2A.jpeg
│   ├── revelacion-2B.jpeg
│   ├── revelacion-3A.jpeg
│   └── revelacion-3B.jpeg
├── qr/                       # Un QR por grupo → abre su tarjeta (PNG para imprimir + SVG escalable)
│   ├── qr-1A.png / qr-1A.svg
│   ├── qr-2A.png / qr-2A.svg
│   ├── qr-2B.png / qr-2B.svg
│   ├── qr-3A.png / qr-3A.svg
│   ├── qr-3B.png / qr-3B.svg
│   └── hoja-imprimible.html  # Hoja lista para imprimir y recortar los 5 QR
└── README.md
```

---

## 📲 Los códigos QR

Cada QR apunta a la **ruta raw** de la imagen de su grupo dentro de este repositorio. Al escanearlo, se abre directamente la tarjeta de revelación en el navegador del teléfono.

| Grupo | QR | Abre esta imagen (ruta raw) |
|-------|-----|------------------------------|
| **1A** | `qr/qr-1A.png` | https://raw.githubusercontent.com/Gerardo93/raffler-preescolar/main/imagenes/revelacion-1A.jpeg |
| **2A** | `qr/qr-2A.png` | https://raw.githubusercontent.com/Gerardo93/raffler-preescolar/main/imagenes/revelacion-2A.jpeg |
| **2B** | `qr/qr-2B.png` | https://raw.githubusercontent.com/Gerardo93/raffler-preescolar/main/imagenes/revelacion-2B.jpeg |
| **3A** | `qr/qr-3A.png` | https://raw.githubusercontent.com/Gerardo93/raffler-preescolar/main/imagenes/revelacion-3A.jpeg |
| **3B** | `qr/qr-3B.png` | https://raw.githubusercontent.com/Gerardo93/raffler-preescolar/main/imagenes/revelacion-3B.jpeg |

> ⚠️ Los QR ya están generados apuntando a la cuenta **Gerardo93**, rama **main**, carpeta **imagenes/**. Para que funcionen, las imágenes deben subirse con **exactamente** esos nombres y en esa ruta (ver más abajo).

---

## 🎡 La intención: una app web móvil (la tómbola — próxima fase)

> Esta primera entrega es para una **rifa física** (se sacan las tarjetas/QR a mano). La versión digital queda planeada para una **siguiente ocasión**.

La visión completa es convertir esto en una **aplicación web móvil** — una **tómbola digital** — que cualquier maestra pueda abrir desde su celular el día del evento:

- **Una sola página web** (mobile-first), publicada en GitHub Pages y accesible por link o por un QR proyectado en pantalla.
- **Sorteo en vivo y animado:** al presionar el botón, una animación tipo tómbola/ruleta "revuelve" los grupos y revela el resultado.
- **Asignación justa y sin repetición:** cada una de las 5 maestras queda asignada a un grupo distinto (1A, 2A, 2B, 3A, 3B); ningún grupo se repite.
- **Transparente:** el orden de revelación se hace en público y, al final, muestra la **tarjeta oficial** de cada maestra (las mismas imágenes de `imagenes/`).
- **Rápido:** sin instalar nada — se abre en el navegador del teléfono.

### Flujo previsto de la app
1. Se capturan (o pre-cargan) los nombres de las 5 maestras.
2. Botón **"¡Iniciar tómbola!"** → animación aleatoria.
3. Una a una, se revela la asignación maestra → grupo, mostrando su tarjeta de revelación.
4. Pantalla final con el resumen de las 5 asignaciones, lista para tomar foto/compartir.

> 💡 Cuando se construya, vivirá en `index.html` (raíz del repo) y se publicará en
> `https://gerardo93.github.io/raffler-preescolar/`.

---

## ⬆️ Cómo subir esto al repositorio (cuenta Gerardo93)

> Importante: este contenido se preparó **localmente** y **no fue subido** desde aquí. Debe publicarse desde tu cuenta personal **Gerardo93**.

### Opción A — Web (la más simple, garantiza que se sube como Gerardo93)
1. Inicia sesión en GitHub con tu cuenta **Gerardo93** en el navegador.
2. Abre https://github.com/Gerardo93/raffler-preescolar
3. **Add file → Upload files** y arrastra las carpetas `imagenes/` y `qr/` y el `README.md`.
4. Confirma el commit a la rama **main**.

### Opción B — Línea de comandos (autenticado como Gerardo93)
```bash
cd raffler-preescolar
git init
git add .
git commit -m "Revelación de grado 2026-2027: tarjetas + QR raw"
git branch -M main
git remote add origin https://github.com/Gerardo93/raffler-preescolar.git
git push -u origin main
```
> Asegúrate de que `git`/`gh` estén autenticados como **Gerardo93** (no como otra cuenta) antes del push.

---

## ✅ Verificación rápida tras subir
1. Abre cualquier ruta raw de la tabla de arriba → debe mostrarse la tarjeta.
2. Escanea el QR correspondiente con el celular → debe abrir esa misma imagen.

---

*Ciclo escolar 2026-2027 · Revelación de Grado · Proceso de asignación rápido, justo y transparente.*
