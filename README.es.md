[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | 🇪🇸 **Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Comparatore

![Comparatore: pega dos textos, mira el diff](docs/screenshot-comparatore-es.png)

![Demostración de Comparatore: pega, compara, guarda — paso a paso](docs/demo-comparatore-es.gif)

Web app, tu **comparador local de textos**: pega el texto A y el texto B, diff palabra por palabra con similitud %, añadidos/quitados resaltados, historial con media, gráfico por comparación y exportar TXT. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🔍 Diff LCS por palabras (primeras 500 por texto), similitud %, conteos iguales/añadidas/quitadas
- 🟩🟥 Añadidos verdes, quitados rojos tachados, vista inline legible
- 📊 Historial con similitud media + gráfico de barras, búsqueda por título, exportar CSV
- 📤 Exportar diff TXT, cero dependencias, instalable, 100% offline, 🌐 5 idiomas UI

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Comparatore.git
cd BoduareLabs-NEW-Comparatore
```

1. Abre `index.html` (o `python3 server.py`).
2. + Nuevo: pega el texto A y el texto B, pulsa Comparar, revisa, Guarda.
3. El Resultado muestra el diff resaltado; el historial sigue la similitud.

## Privacidad

Todo queda en tu dispositivo (localStorage). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
