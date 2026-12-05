# Cisco — actualizaciones oficiales

Este repositorio público contiene únicamente archivos de distribución de Cisco para Android. El código fuente y los datos privados del proyecto permanecen en el repositorio privado.

## Archivos

- `manifest.json`: versión publicada que consulta la aplicación.
- `releases/`: no se usa para almacenar el código fuente. Las APK se adjuntan como activos de una GitHub Release.

## Formato del manifiesto

La aplicación espera un único objeto JSON con estos campos:

```json
{
  "versionCode": 8,
  "versionName": "0.1.6",
  "apkUrl": "https://github.com/JavikoHasan/cisco-updates/releases/download/v0.1.6/Cisco-0.1.6.apk",
  "sha256": "SHA256_DE_64_CARACTERES_HEXADECIMALES",
  "releaseNotes": "Descripción de la actualización."
}
```

**Importante:** no publiques un manifiesto hasta que la APK correspondiente esté subida y se haya calculado su SHA-256 real. La aplicación verifica ese hash antes de abrir el instalador.

## Instalación y conservación de datos

Las actualizaciones deben conservar el mismo identificador de paquete y la misma firma de Android que la instalación anterior. No desinstales Cisco para actualizarlo: usa el instalador que abre la propia aplicación.

Este repositorio no debe contener código fuente, claves de firma, contraseñas ni tokens.
