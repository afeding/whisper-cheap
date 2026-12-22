# Whisper Cheap

App de Windows para dictar: graba con una hotkey global, transcribe en local con Parakeet V3 (ONNX), limpia el texto con OpenRouter si está activado y lo pega en la app activa. Python, PyQt6 y pywebview. `web/` es la landing en Next.js y va aparte.

## Mapa

- `src/main.py` conecta todo; `src/managers/` tiene audio, modelo, transcripción, estado, historial, hotkey y updater.
- `src/ui/web_settings/` son los ajustes; `src/utils/paste.py`, el pegado; `src/utils/llm_client.py`, OpenRouter y sus proveedores por modelo.
- En desarrollo la config es `config.json` en la raíz y los datos van en `.data/`. En el exe, todo va en `%APPDATA%\whisper-cheap`.
- `.data/logs/app.log` es lo primero que hay que mirar para depurar.

## Reglas

- Los callbacks de hotkey, tray y UI no se bloquean con transcripción, red ni disco.
- Un solo worker procesa los trabajos en orden. Con trabajos pendientes no se aceptan grabaciones nuevas.
- El audio es mono `float32` a 16 kHz, con un máximo de 120 s. Evita resampling extra.
- Managers desacoplados, con dependencias en `__init__`. Imports absolutos desde `src` y `pathlib` para rutas.
- La clave de OpenRouter vive en la config. `config.json` está versionado en un repo público: déjalo siempre sin clave. No se empaqueta en el exe.

## Trampas

- `onnxruntime` está fijado a `1.20.1`. Cambiarlo afecta a PyInstaller; `build_config.spec` copia sus DLL para evitar `DLL load failed`.
- `src/__version__.py` e `installer/WhisperCheap.iss` llevan la misma versión.
- El updater busca en GitHub Releases un asset llamado exactamente `WhisperCheapSetup.exe`.
- `main.py` borra el historial al arrancar (`history_manager.clear_all()`).
- Las hotkeys usan `pynput`, no `keyboard`.
- Si Inno falla con "archivo en uso", suele ser la app abierta en el tray.

## Verificar

`pytest tests/ -v` usa mocks. Micrófono, hotkeys y pegado se prueban a mano en Windows. La app se arranca con `python -m src.main`; el empaquetado está en `README.md`.
