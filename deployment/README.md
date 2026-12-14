# Publicación en Cloudflare Pages

Preparado para Cloudflare Pages (plan gratuito), con HTML estático generado por Astro. No requiere servidor permanente, base de datos ni claves de IA.

## Proyecto creado

Cloudflare Pages: `pabloamion-portfolio`, modalidad **Direct Upload**, con publicación automática mediante GitHub Actions y Wrangler: **https://pabloamion-portfolio.pages.dev/**. [Primera publicación automática verificada, el 9 de diciembre de 2026](https://github.com/pamionj/portafolio-ingenieria-informatica/actions/runs/48430309269).

El PDF público `PabloAmion_CV.pdf` corresponde al CV general actualizado el 14 de diciembre de 2026, exportado desde el Word revisado por su autor. Conserva dos páginas, texto extraíble y diez enlaces activos. SHA-256: `ca524358ab6be6f5be3632dcfc21917fe04f80dfaca22f32633ec978cf068b04`. Los cuatro botones de descarga conservan la ruta `/PabloAmion_CV.pdf`; después de cada publicación se comprueba que la descarga pública coincida byte a byte con este archivo.

## Actualizaciones en Cloudflare Pages

El primer paquete se publica mediante Direct Upload. Para actualizar, compilar, ejecutar las pruebas y subir el contenido de `dist/` al mismo proyecto. No crear otro proyecto para cada versión.

Está preparado `.github/workflows/deploy.yml` para publicar mediante GitHub Actions con Wrangler en el proyecto existente. Se ejecuta automáticamente al subir a `main` cambios de código, archivos públicos (incluido `public/PabloAmion_CV.pdf`), dependencias, configuración o el propio workflow. También permite ejecución manual desde Actions. Antes de publicar ejecuta la comprobación de tipos, la compilación y las pruebas.

Para habilitarlo, configurar una vez en **Settings > Secrets and variables > Actions** los secretos `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`. El token requiere **Account > Cloudflare Pages > Edit**, limitado a la cuenta que aloja `pabloamion-portfolio`. No incluir sus valores en archivos, commits ni mensajes. El workflow comprueba que existan ambos secretos y se detiene con un error claro si falta alguno. La variable de repositorio `SITE_URL` controla la URL canónica y usa Pages como valor inicial. Ambos secretos están configurados en el repositorio.

Direct Upload admite CI con Wrangler, pero no se convierte en la integración Git nativa del panel. [Guía oficial](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/).

### Seguridad del despliegue

- Todas las Actions de verificación y publicación están fijadas a SHA completos contrastados con los repositorios oficiales. Las Actions de GitHub utilizadas tienen firmas verificadas; el commit oficial de `cloudflare/wrangler-action` no está firmado. La fijación evita que se cambie el código ejecutado moviendo una etiqueta como `v4`; no sustituye la revisión del código ni garantiza que no existan vulnerabilidades.
- Wrangler está fijado a `4.172.1`, la versión usada en la primera publicación automática verificada.
- Compilación y despliegue usan runners separados. El job de compilación no recibe secretos de Cloudflare. El job de despliegue descarga el artefacto de la misma ejecución y no instala ni ejecuta las dependencias del portafolio.
- El checkout no conserva credenciales Git y los permisos de `GITHUB_TOKEN` siguen limitados a lectura del contenido.
- La publicación solo se ejecuta desde `main`. El flujo de trabajo para nuevos cambios es rama, pull request, comprobación `build` aprobada y fusión a `main`. No se exige aprobación de otra persona porque el repositorio tiene un único mantenedor.
- El token de Cloudflare con `Pages: Edit` y alcance de cuenta sigue pudiendo modificar otros proyectos Pages de esa cuenta. Separar proyectos personales y de clientes en cuentas distintas reduce ese alcance; esta configuración no migra ni cambia la cuenta de biomagnetismo.

### Alternativa: integración Git nativa para un proyecto nuevo

1. Crear un repositorio en `pamionj` con este proyecto y su `package-lock.json`.
2. En Cloudflare, crear un proyecto **Pages** mediante integración GitHub. Dar acceso solo al repositorio del portafolio.
3. Rama: `main`. Comando: `npm run build`. Directorio: `dist`. Variable de compilación: `NODE_VERSION=24`.
4. Conservar el hostname real que entregue Cloudflare. No asumir que un nombre específico está disponible.
5. Verificar el sitio público, PDF y enlaces.

Se puede subir `dist` mediante Direct Upload, pero Git es preferible para despliegues automáticos. Son modalidades distintas: no crear Direct Upload esperando convertir después ese mismo proyecto a integración Git.

## URL canónica

La URL predeterminada es `https://pabloamion-portfolio.pages.dev`. Para publicar bajo otra URL, configurar `SITE_URL` al compilar y volver a desplegar. Esto actualiza canonical, Open Graph, JSON-LD, robots y sitemap juntos.

## Documentación

- [Cloudflare: Direct Upload e integración continua](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)
- [Cloudflare: límites gratuitos](https://developers.cloudflare.com/pages/platform/limits/)
- [Cloudflare: integración Git](https://developers.cloudflare.com/pages/get-started/git-integration/)
