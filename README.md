# Metaterrace AR menu

Build web (archivos ya compilados) de un menú de realidad aumentada (AR) para Metaterrace. La aplicación detecta una imagen con la cámara del móvil, mediante el SDK de Onirix, y superpone modelos 3D de platos, cócteles y otros elementos del menú.

## Contenido

```
index.html            Punto de entrada
js/                   Código de la aplicación y librerías (con source maps) y onirix_native_sdk.wasm
css/                  Hoja de estilos
img/                  Imágenes de la interfaz
draco/                Decodificadores Draco para los modelos comprimidos
announcers/           Modelos 3D (.glb) de cabecera por categoría
food/, cocktails/     Modelos 3D (.glb) de platos y cócteles
nfts/, misc/          Modelos 3D (.glb) adicionales, textura HDR y vídeo base
```

Es una aplicación Vue compilada con Vue CLI; las rutas son relativas, por lo que puede servirse desde cualquier carpeta.

## Cómo servirlo

Son archivos estáticos: basta con publicar la raíz del repositorio en cualquier servidor web estático. Para probarlo en local:

```sh
npx serve .
# o
python3 -m http.server 8080
```

El acceso a la cámara requiere HTTPS (o `localhost`), y el tipo MIME `application/wasm` debe estar habilitado para los archivos `.wasm`.

## Ramas

- `main`: build publicada.
- `fixes`: rama con cambios adicionales.
