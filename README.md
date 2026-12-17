# Portafolio de Rony Carpio

Mi portafolio personal: un cuarto en 3D que puedes recorrer. Cada objeto abre una sección con mis proyectos, tecnologías, trayectoria, gustos y contacto.

**Verla en línea:** https://ronyc7.github.io

Es una página estática: no necesita instalar nada ni base de datos.

## Verla en tu computadora
Usa un servidor local. Si abres `index.html` con doble clic, el cuarto 3D no muestra las fotos (portadas, camisas, tele), porque el navegador no lo permite desde un archivo.

Opción 1, con Python, desde esta carpeta:

```
python -m http.server 8765 --bind 127.0.0.1
```

y abre http://127.0.0.1:8765

Opción 2, en Visual Studio Code: clic derecho en `index.html` y "Open with Live Server".

## Cambiar imágenes
Ponlas en la carpeta `fotos`, con el nombre exacto en minúsculas (por ejemplo `juego-1.jpg`). Sirven jpg, jpeg, png y webp. Si falta alguna, la página muestra un dibujo en su lugar.

## Cambiar textos
Están en `index.html`. Usa Ctrl+F para buscar la frase que quieras cambiar.

## Subir cambios
Después de editar, abre una terminal en esta carpeta y ejecuta:

```
git add -A
git commit -m "Describe aquí lo que cambiaste"
git push
```

GitHub Pages publica la nueva versión en uno o dos minutos. Si no ves el cambio, recarga con Ctrl+F5.

## Créditos
Sofá: © Wayfair, LLC. Planta: © Darmstadt Graphics Group. Ambos por Eric Chadwick, con licencia CC BY 4.0, adaptados.
