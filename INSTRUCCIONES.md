# 📱 Guía de Instalación — Sonne Correo PWA

## ¿Qué es una PWA?
Una **Progressive Web App (PWA)** funciona como una app nativa en tu celular
pero se instala desde el navegador. No necesitas App Store ni Google Play.

---

## 🍎 iPhone (iOS — Safari)

1. Abre **Safari** en tu iPhone  
2. Navega a la URL donde tengas alojada esta PWA  
3. Toca el botón de **Compartir** (cuadro con flecha hacia arriba, en la barra inferior)  
4. Desliza hacia abajo y toca **"Agregar a pantalla de inicio"**  
5. Escribe el nombre **"Sonne Correo"** y toca **"Agregar"**  
6. ¡Listo! Aparecerá el ícono en tu pantalla de inicio como una app normal  

> ⚠️ **Importante:** en iPhone, la PWA SOLO se puede instalar desde **Safari**.
> Chrome y otros navegadores no soportan esta función en iOS.

---

## 🤖 Android (Chrome)

1. Abre **Chrome** en tu Android  
2. Navega a la URL donde tengas alojada esta PWA  
3. Chrome mostrará automáticamente un banner en la parte inferior que dice  
   **"Agregar Sonne Correo a pantalla de inicio"** — toca **"Instalar"**  
4. Si no aparece el banner, toca los **3 puntos (⋮)** arriba a la derecha  
   y selecciona **"Agregar a pantalla de inicio"** o **"Instalar app"**  
5. ¡Listo! Se instalará como una app con su propio ícono  

---

## 🌐 ¿Dónde alojar la PWA?

Necesitas subir los archivos a un servidor web con HTTPS. Opciones gratuitas:

| Servicio | URL | Gratis |
|---|---|---|
| **GitHub Pages** | pages.github.com | ✅ |
| **Netlify** | netlify.com | ✅ |
| **Vercel** | vercel.com | ✅ |
| **Firebase Hosting** | firebase.google.com | ✅ |

### Pasos rápidos con Netlify:
1. Ve a **app.netlify.com**
2. Crea una cuenta gratuita
3. Arrastra la carpeta `sonne-pwa` a la zona de drop
4. Netlify te dará una URL como `https://tu-app.netlify.app`
5. Esa URL es la que usas para instalar la app

---

## 📁 Archivos incluidos

```
sonne-pwa/
├── index.html      ← App principal
├── manifest.json   ← Configuración PWA
├── sw.js           ← Service Worker (cache offline)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

---

## ✅ Características de la app

- 🎨 Splash screen animado al abrir
- 📊 Barra de progreso de carga
- 🔄 Botones Atrás / Adelante / Inicio / Recargar
- 📡 Indicador de estado de conexión
- ❌ Pantalla de error si no hay internet
- 💾 Cache offline del shell de la app
- 📱 Optimizada para notch y safe areas en iPhone X+
