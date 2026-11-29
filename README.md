# Inled Pulsar OS F-Droid Repository

Repositorio oficial de aplicaciones Android para [Pulsar OS](https://github.com/Inled-Pulsar-OS) e [InledGroup](https://github.com/InledGroup).

## Cómo añadir el repositorio

### 1. Enlace directo en Android
Si estás en tu teléfono Android con F-Droid, Droid-ify o Neo Store instalado:
- [Añadir a F-Droid](fdroidrepos://fdroid.inled.es/repo)

### 2. URL del Repositorio
```text
https://fdroid.inled.es/repo
```

## Aplicaciones Disponibles

| Aplicación | Paquete | Descripción |
|---|---|---|
| **Pulsar Phone** | `es.inled.pulsarphone` | Integración móvil/escritorio y duplicación de pantalla para Pulsar OS |
| **Sayri Mobile** | `es.inled.sayri` | Copiloto IA en Android sincronizado con Pulsar OS |

El frontend en `index.html` muestra estas aplicaciones con su versión y un botón de descarga directa del APK, leyendo las versiones de `repo/index-v1.json`.

## Publicación automática

1. Un push a `main` en `Inled-Pulsar-OS/pulsar-phone` compila y firma el APK con la clave del repo y lo sube a `InledGroup/fdroid-repo` (secreto `FDROID_DEPLOY_TOKEN` en el repo de la app, un PAT con permiso de escritura en este repo).
2. Ese push dispara este workflow: verifica/firma todos los APK con la clave del repo, ejecuta `fdroid update`, actualiza los índices firmados y despliega la web.
3. Los commits generados por este workflow llevan `[skip ci]` para no crear bucles.

> **Importante:** las versiones antiguas de Pulsar Phone estaban firmadas con una clave *debug* (`8b4ca1f3…`). Android no permite actualizar entre firmas distintas: quien tenga esa versión instalada debe desinstalarla una vez e instalar la nueva (`dc3cffc5…`). Las instalaciones nuevas no tienen este problema.

## Vídeo: configurar el repositorio en Droid-ify

https://hosted.inled.es/cdn/fdroid-repo-how-to.mp4

---
Licenciado bajo MIT-INLED
