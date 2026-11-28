# Pipeline DevSecOps para una aplicación web vulnerable

Trabajo práctico del curso **DevSecOps & Cloud Security** (EkoParty Hackademy), realizado por **Diego Ortiz**.

> **Advertencia:** esta aplicación es vulnerable a propósito y se usa solo con fines educativos. No ingresar datos, contraseñas ni claves reales.

- **Aplicación publicada:** https://ortizdiego-devsecops.vercel.app
- **Proyecto base:** [vulnerable-web-app](https://github.com/GinoDevOps/vulnerable-web-app)

## Objetivo

Construir la imagen de la aplicación a partir de su Dockerfile y desplegarla automáticamente mediante un pipeline que incorpore controles de seguridad.

## Tecnologías

| Componente | Uso |
|---|---|
| Node.js y Express | Aplicación web |
| Docker | Imagen de la aplicación (base `node:8`) |
| GitHub Actions | Pipeline de CI/CD |
| Vercel (preset Container) | Publicación de la aplicación |

## Pipeline

Está definido en `.github/workflows/deploy.yml`. Se ejecuta con cada `push` a `master` y también de forma manual.

```text
Betterleaks ──┬── CodeQL ───┬
              ├── Semgrep ──┼── OWASP ZAP ── Despliegue en Vercel
              └── Snyk ─────┘
```

| Etapa | Tipo de control | Qué hace |
|---|---|---|
| Betterleaks | Búsqueda de secretos | Analiza los archivos en busca de claves expuestas |
| CodeQL | SAST | Analiza el código JavaScript |
| Semgrep | SAST | Aplica las reglas `security-audit`, `owasp-top-ten` y `javascript` |
| Snyk | SCA | Analiza las librerías e informa fallas de severidad alta o crítica |
| OWASP ZAP | DAST | Construye la imagen, levanta la app en un contenedor temporal y hace un análisis pasivo |
| Vercel | Despliegue | Publica la aplicación en producción |

## Medidas aplicadas

- **Controles antes del despliegue:** la publicación se ejecuta después de las etapas de análisis.
- **Credenciales:** los tokens e identificadores se guardan como secretos de GitHub Actions.
- **Pruebas dinámicas aisladas:** ZAP analiza un contenedor temporal dentro de GitHub Actions, no el sitio publicado.
- **Un solo camino de despliegue:** `vercel.json` desactiva el despliegue automático desde Git, para que publique el pipeline.
- **Dependencias:** están activadas las alertas de Dependabot.
- **Compatibilidad con Snyk:** el repositorio tiene `package-lock.json` y `npm-shrinkwrap.json`. Durante esa etapa se usa un solo archivo de versiones, sin modificar el repositorio.

### Criterio ante los hallazgos

En esta versión, **los hallazgos se informan pero no bloquean el despliegue**, porque la aplicación es vulnerable a propósito. Un error que haga fallar una etapa sí detiene las etapas que dependen de ella. En un entorno real habría que definir umbrales de bloqueo y corregir las fallas antes de publicar.

## Resultados

Resultados registrados en noviembre de 2026. Pueden cambiar a medida que se actualizan las reglas y las bases de vulnerabilidades.

### Resumen

| Fuente | Resultado |
|---|---|
| GitHub Code scanning | 53 hallazgos |
| Dependabot | 56 alertas: 7 críticas, 25 altas, 16 moderadas y 8 bajas |
| OWASP ZAP | 0 tipos de alerta altos, 3 medios, 8 bajos y 6 informativos |

Los totales no deben sumarse: distintas herramientas pueden informar el mismo problema.

### Code scanning por herramienta

| Herramienta | Hallazgos |
|---|---|
| CodeQL | 5 |
| Semgrep OSS | 24 |
| Snyk Open Source (severidad alta o crítica) | 24 |
| Betterleaks | 0 |
| **Total** | **53** |

Que Betterleaks no informe hallazgos no garantiza que no haya secretos en el código: `server.js` tiene una clave de sesión escrita directamente, identificada al leer el archivo.

### CodeQL: problemas detectados

- Uso de datos del usuario en rutas de archivos.
- Falta de límite de solicitudes (*rate limiting*).
- Falta de protección contra CSRF.
- Cookie de sesión accesible desde JavaScript.
- Cookie de sesión que puede enviarse sin cifrado.

### OWASP ZAP: principales observaciones

- Política de seguridad de contenido (CSP) ausente o incompleta.
- Falta de protección contra *clickjacking*.
- Cookies sin los atributos `HttpOnly` o `SameSite`.
- Encabezados de seguridad ausentes.
- La cabecera `X-Powered-By` expone información del servidor.
- Posible XSS, informado a nivel informativo y no confirmado por este análisis.

## Mejoras pendientes

Las vulnerabilidades de la aplicación no fueron corregidas. Para un entorno real se recomienda:

1. Actualizar la imagen base y las dependencias.
2. Quitar del código la clave de sesión y guardarla como secreto.
3. Configurar las cookies con `HttpOnly`, `Secure` y `SameSite`.
4. Validar las entradas del usuario y las rutas de archivos.
5. Agregar protección contra CSRF, límite de solicitudes y encabezados de seguridad.
6. Ejecutar el contenedor con un usuario sin privilegios.
7. Fijar las versiones de las herramientas del pipeline.
8. Bloquear el despliegue ante hallazgos que superen el umbral definido.

## Reportes

Cada ejecución en la pestaña **Actions** genera los archivos de Betterleaks, Semgrep, Snyk y OWASP ZAP, disponibles mientras GitHub los conserve. Los resultados cargados en **Security** requieren permisos sobre el repositorio.

## Ejecución local

Con Docker instalado:

```bash
docker build -t vulnerable-web-app .
docker run --rm -p 127.0.0.1:8080:8080 vulnerable-web-app
```

Después, abrir http://localhost:8080.

## Configuración del pipeline

Para usarlo en otro repositorio se necesitan estos secretos:

| Secreto | Uso |
|---|---|
| `SNYK_TOKEN` | Análisis con Snyk |
| `VERCEL_TOKEN` | Autenticación en Vercel |
| `VERCEL_ORG_ID` | Cuenta o equipo de Vercel |
| `VERCEL_PROJECT_ID` | Proyecto de Vercel |