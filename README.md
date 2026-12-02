# NATURALABS CAMERA CONFIG 1.1.0

Generador local de prompts cinematográficos para web/PWA y escritorio Windows con Electron.

## Incluye
- Biblioteca ampliada de cuerpos de cámara (ARRI, RED, Sony, Canon, Blackmagic, Panavision y película).
- Biblioteca ampliada de ópticas esféricas, anamórficas, vintage y zoom.
- Controles de sensor/formato, relación de aspecto, focal, apertura, FPS, obturación, ISO/EI y balance de blancos.
- Controles de foco, soporte/movimiento, ciencia de color, textura/grano, curva de contraste y altas luces.
- Generador de prompts, copia, guardado local, presets, configuraciones e historial.
- Importación y exportación de setups en JSON.
- PWA instalable; persistencia local en el navegador.

## Requisitos
Node.js 20 o superior y npm.

## Desarrollo
```bash
npm install
npm run dev
```

## Compilar la web/PWA
```bash
npm run build
npm run preview
```
Publicar el contenido de `dist/` en un hosting HTTPS para habilitar instalación PWA y service worker.

## Aplicación Windows
En Windows:
```bash
npm install
npm run dist:win
```
El instalador NSIS se genera en `release/`.
También se incluye `.github/workflows/build-windows.yml` para compilar el instalador en GitHub Actions.

## Datos
Las configuraciones, presets e historial se guardan en el almacenamiento local del navegador/dispositivo. Exportá los setups JSON para hacer copias de seguridad o transferirlos.
