# OpticPlay TV

App de televisión IPTV para Android (móvil y TV). Versión **2.1**.

## Descargar

[OpticPlay TV 2.1 (APK)](https://raw.githubusercontent.com/ecantillo229/opticplay-tv/main/apk/OpticPlay-TV-2.1.apk)

## Archivos de control

| Archivo | Para qué sirve |
| --- | --- |
| `licencia.json` | Va **firmado digitalmente**; la app rechaza cualquier licencia sin esa firma. `"estado":"activa"` o `"inactiva"`. Con `inactiva`, la app se bloquea (código LIC-01). Revisa al abrir; sin conexión funciona hasta 7 días. |
| `version.json` | Última versión. Si `versionCode` es mayor que la instalada, la app ofrece actualizar. `"force": true` la hace obligatoria. |

## Publicar una versión nueva
1. Subir la APK a `apk/`.
2. En `version.json`: subir `versionCode`, cambiar `versionName`, el enlace de la APK y las notas.
