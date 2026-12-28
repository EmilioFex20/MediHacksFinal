# Allergy Detector

Prototipo de app hecho para MediHacks: una interfaz en KivyMD con inicio de sesión y un script que describe imágenes de la cámara con Azure AI Vision.

## Contenido

- `main.py`: abre la app (pantalla de inicio y login)
- `login.py`: valida al usuario contra MySQL
- `quickstart.py`: toma una foto y extrae descripción y texto con Azure

## Uso

```bash
pip install -r requirements.txt kivy kivymd
python main.py
```

Configura tu base de datos MySQL en `config.ini`. Para `quickstart.py` define las variables `VISION_ENDPOINT` y `VISION_KEY`.

## Limitaciones

Es un prototipo de hackathon. Las contraseñas se comparan en texto plano, así que no debe usarse con usuarios reales.
