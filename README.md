# OpticPlay TV

App de televisión para Android TV y celular (horizontal). Versión **beta**.

## Descargar

[OpticPlay TV 1.4.0 beta (APK)](https://github.com/ecantillo229/opticplay-tv/raw/main/apk/OpticPlay-TV-1.4.0-beta.apk)

## Archivos de control

| Archivo | Para qué sirve |
| --- | --- |
| `licencia.json` | **Va firmado digitalmente** con una llave que solo tiene el desarrollador; la app rechaza cualquier licencia sin esa firma.  `"estado": "activa"` o `"inactiva"`. Con `inactiva`, la app se bloquea en todos los equipos (código LIC-01). La app revisa al abrir y cada 6 horas; sin conexión sigue funcionando hasta 7 días. |
| `version.json` | Última versión publicada. Si `versionCode` es mayor que la instalada, la app ofrece actualizar. Con `"obligatoria": true` no deja seguir sin actualizar. |

## Publicar una versión nueva

1. Subir la APK a la carpeta `apk/`.
2. En `version.json` cambiar `version`, subir `versionCode` en 1, poner el enlace de la APK nueva y las notas.
