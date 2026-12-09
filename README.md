# dynamic-web

Práctica de web dinámica con [web.py](https://webpy.org/) dentro de un contenedor Docker. Proyecto académico (UTEC Tulancingo, 2022), sin mantenimiento.

## Contenido

```
code/main.py            aplicación web.py: la ruta / responde "Hello, world!"
code/templates/         plantillas HTML de la práctica (aún sin conectar a rutas)
docker/dockerfile       imagen Ubuntu 20.04 con Python 3 y web.py 0.62
docker/requirements.txt dependencias de Python
```

## Ejecutar

Construye la imagen desde `docker/` y monta `code/` dentro del contenedor:

```bash
cd docker
docker build -t dynamicweb:0.1 .
docker run -it -v "$(pwd)/../code":/home/ -p 127.0.0.1:8080:8080 --name dynamicweb dynamicweb:0.1
```

Dentro del contenedor:

```bash
python3 main.py
```

La aplicación queda en `http://127.0.0.1:8080`.

## Licencia

GPL-3.0. Ver [LICENSE](LICENSE).
