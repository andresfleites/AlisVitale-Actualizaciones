# Publicaciones de Alisvitale
Canal de distribución de Windows y Android. No contiene datos del negocio, bases de datos, credenciales ni la clave privada de firma.

## Preparar una actualización
En el equipo de desarrollo ejecuta `node tools/prepare-publication.cjs CARPETA_ENTREGA`. Se crea una carpeta publicacion_VERSION con el instalador Windows, el APK, los manuales y stable.json firmado. La clave privada permanece en el equipo de desarrollo, fuera del código y los instaladores. Consérvala con una copia segura: sin esa identidad no se puede publicar una actualización que acepten las aplicaciones.

## Publicar
1. En Releases crea una publicación con etiqueta vVERSION, por ejemplo v0.9.16.
2. Sube únicamente los archivos de publicacion_VERSION. No subas Fuente_*.zip, copias JSON del negocio, almacenes Android ni claves privadas.
3. Publica la release estable. El flujo comprueba la firma y descarga ambos instaladores para validar sus hashes antes de activar stable.json en main. Las versiones preliminares y borradores no activan el canal.
4. Comprueba que el flujo terminó en verde y que la aplicación puede consultar la publicación.

El repositorio debe ser público para que los clientes descarguen sin cuenta. El propietario autorizó este repositorio público exclusivamente para instaladores y documentación; el repositorio de la aplicación y los datos permanecen privados. La rama principal solo necesita README, este flujo, la clave pública de verificación y stable.json. Los archivos de aplicación se distribuyen como assets de Releases.

## En la aplicación
Consulta automática al abrir y cada día mientras permanezca abierta, o botón Buscar actualizaciones en Ajustes. La descarga muestra progreso y verifica firma del manifiesto, tamaño y SHA-256. Windows abre el instalador completo tras confirmación. Android verifica además identificador, código de versión y certificado del APK y utiliza el instalador del sistema; puede pedir autorización para instalar desde Alisvitale. Ninguna plataforma omite las confirmaciones de seguridad del sistema ni desinstala la aplicación anterior.

## Publicar sin controlar el escritorio
En este equipo, `python tools/release-channel/publish_local.py` usa la credencial existente de Git en memoria, sin imprimirla ni abrir ventanas. Comprueba los archivos previstos y sus hashes; crea un borrador, sube los seis archivos y solo entonces publica. El script actual está limitado a 0.9.16: para otra versión actualiza sus constantes y prepara primero la entrega y el manifiesto firmado.
