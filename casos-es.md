# Jidis · Casos técnicos y trayectoria

[Volver al perfil visual](README.md)

## Construyo sistemas. Demuestro cómo funcionan.

**Backend / Full Stack · C# / .NET · Node.js · Integrations · Software engineering**

Soy Ismael Díaz, ingeniero en sistemas con más de siete años de trayectoria. Diseño APIs, integraciones y aplicaciones con especial atención a los fallos, los datos y la calidad de entrega. Aquí puedes explorar decisiones de ingeniería en mis proyectos personales.

[LinkedIn](https://www.linkedin.com/in/jidis/) · [English version](README.en.md) · [Cuaderno de ingeniería](https://github.com/Jigdis/muestras-de-codigo)

| Trayectoria | Casos explorables | Enfoque |
| --- | --- | --- |
| **7+ años** | **09** | Evidencia, confiabilidad y entrega |

## 01 · Proyectos personales

Código original y reconstrucciones identificados. Cada caso tiene alcance explícito y enlaces públicos.

### 01 · Rutli — Evitar aportes duplicados cuando se pierde una respuesta

**Problema:** Una interrupción de red no debe producir dos reportes de transporte.  
**Decisión:** Conservar la solicitud y su clave de idempotencia en el cliente; resolver la escritura dentro de una transacción del servidor.  
**Evidencia:** Extractos del piloto y reconstrucción ejecutable. La prueba ilustra el reintento, no una cifra de disponibilidad productiva.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/) · [Flujo original](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/extractos-del-piloto.md) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/idempotencia.test.mjs)

### 02 · SpatialyX — Procesar archivos 3D sin confundir éxito y fallo

**Problema:** Un trabajo repetido o un resultado parcial no debe aparecer como procesado correctamente.  
**Decisión:** Modelar transiciones explícitas, cola determinista y repositorio desacoplado con copias defensivas.  
**Evidencia:** Tres módulos originales completos. Compilación estricta y 5/5 pruebas locales del extracto, con datos sintéticos. Blender real y durabilidad quedan fuera.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/) · [Dominio](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/domain/processing-job.ts) · [Cola](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/infrastructure/in-memory-processing-job-queue.ts) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/flow.test.cjs)

### 03 · Operion — Versionar artefactos sin perder historial

**Problema:** Una revisión nueva no debe borrar el historial ni permitir lectura entre organizaciones.  
**Decisión:** Separar el servicio de versiones de la persistencia de bytes y comprobar el alcance de organización.  
**Evidencia:** Servicio y adaptador completos; pruebas de versiones y aislamiento disponibles. No se afirma uso productivo ni certificación de seguridad.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/) · [Servicio](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/artifact-service.ts) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/artifact-service.test.ts)

### 04 · OptimizarRed — Distinguir evidencia de inferencias

**Problema:** Una lectura de red no basta para concluir la causa de un problema.  
**Decisión:** Representar topología, evaluar hallazgos según su evidencia y agregar series temporales.  
**Evidencia:** Tres módulos originales y pruebas de topología, diagnóstico y agregación. No se divulga la red real.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/) · [Topología](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/build-topology.ts) · [Reglas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/evaluate.ts) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/optimization.test.ts)

### 05 · Rutli · CI/CD — Compilar solamente cuando cambia la identidad del binario

**Problema:** Repetir Gradle y preparar el entorno en cada job consume tiempo sin aumentar cobertura.  
**Decisión:** Identificar el APK por entradas de build y verificar digest, firma, ABI y fuentes antes de reutilizarlo. Conservar checks funcionales y PostGIS aislado.  
**Evidencia:** Medición histórica: restauración HIT de 5 s, job de 7 min 31 s; otra corrida falló al preparar accesibilidad. No son promedios ni ahorros garantizados.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/) · [Acción APK](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/qa-packaged-android.action.yml) · [QA Android](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/p2-android-qa.yml) · [Mediciones](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/README.md)

### 06 · Rutli · Blender QA — Encontrar defectos que una imagen final oculta

**Problema:** Una pose final correcta puede ocultar desplazamientos durante la animación o una exportación de otra revisión.  
**Decisión:** Medir desplazamiento durante el gesto; separar validación del rig, shader NPR y verificación del manifiesto.  
**Evidencia:** Extractos originales y pruebas de integridad de artefactos. La apariencia final del personaje no se presenta como aprobada.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/) · [Shader y rig](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/extracto-blender.md) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/test_manifest.py)

### 07 · Conciliación — Explicar una diferencia de saldo

**Problema:** Los movimientos del periodo pueden cuadrar y aun así existir una diferencia con el saldo anterior.  
**Decisión:** Separar cierre del periodo, continuidad entre periodos y evidencia faltante.  
**Evidencia:** Reconstrucción explícita con datos ficticios y pruebas de reglas. No contiene información financiera real.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/) · [Reglas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/periods.py) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/test_periods.py)

### 08 · Nómina · PEI — Reducir la revisión manual de archivos descargados

**Problema:** Una descarga por lotes necesita comprobar que se obtuvieron los archivos esperados.  
**Decisión:** Organizar la solución por capas y separar validación de archivos de la interacción con el portal.  
**Evidencia:** Código y pruebas sintéticas públicos; el handler de recuperación contiene una simulación. No se asegura recuperación real ni se publica dato personal.

[Recorrido de cinco módulos .NET](https://github.com/Jigdis/muestras-de-codigo/tree/6d122f06952bda954c299d64faca7b946d5910df/09-nomina) · [Validación de archivos](https://github.com/Jigdis/nomina-downloader-pei-gto/blob/1b54a4726616eac9d32982363fe90104e708c420/src/NominaDownloaderPEIGTO.Infrastructure/Services/FileValidationService.cs) · [Pruebas](https://github.com/Jigdis/nomina-downloader-pei-gto/blob/1b54a4726616eac9d32982363fe90104e708c420/tests/NominaDownloaderPEIGTO.Tests/Infrastructure/Services/FileValidationServiceTests.cs)

### 09 · Herramientas personales — Validar documentación y solicitudes antes de procesarlas

**Problema:** Los cambios bilingües pueden dejar rutas sin traducir; una solicitud libre no es todavía una entrada autorizada.  
**Decisión:** Separar comprobación de paridad y enlaces de la extracción de un único objeto JSON, sin ejecutar su contenido.  
**Evidencia:** Dos scripts completos y 11/11 pruebas locales con datos ficticios. No acredita validación semántica, ATS ni envío de solicitudes.

[Caso completo](https://github.com/Jigdis/muestras-de-codigo/tree/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling) · [Validador](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/check_bilingual.py) · [Extractor](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/issue_vacancy.py) · [Pruebas](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/test_bilingual.py) · [Pruebas del extractor](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/test_issue_vacancy.py)

### DocuFlow · prototipo personal

Gestión documental y flujos de aprobación en .NET; separación de API, aplicación, dominio e infraestructura. Implementación localizada en desarrollo; no se afirma preparación productiva. Sin muestra pública validada.

## 02 · Contribución independiente a código abierto

### dumbtv

Clase propia de recuperación acotada del launcher: dos reintentos máximos, cancelación según ventana y 16/16 comprobaciones Java locales. No es un proyecto de autoría íntegra; licencia MIT y atribución conservadas. Sin prueba en dispositivo. [Código, pruebas y procedencia](https://github.com/Jigdis/muestras-de-codigo/tree/6d122f06952bda954c299d64faca7b946d5910df/contribuciones/dumbtv).

## 03 · Desarrollo asistido por IA

Especificar → implementar → revisar → verificar. En proyectos propios delimito permisos, defino criterios de aceptación, separo implementación y revisión, y ejecuto comprobaciones antes de dar un incremento por aprobado. Utilizo GitHub Copilot, ChatGPT, Codex, Claude, OpenCode y Pi/Gentle AI según el contexto.

## 04 · Trayectoria profesional

| Organización y periodo | Aportación profesional |
| --- | --- |
| **Buzzword** · Backend .NET · dic. 2023–actualidad | Integraciones, procesamiento asíncrono, modernización y automatización de procesos financieros y documentales. |
| **IEEG** · Full Stack .NET · may. 2022–ago. 2026 | Desarrollo de sistemas para procesos electorales y administrativos, digitalización y gestión documental. |
| **Emissary** · Full Stack · ene.–abr. 2023 | APIs, integraciones y visualización para seguimiento de operaciones logísticas. |
| **CECyTE Guanajuato** · Web Full Stack · ago. 2019–may. 2022 | Digitalización de procesos educativos, desarrollo de aplicaciones web, seguimiento y mantenimiento. |

La experiencia laboral es exclusivamente curricular: sin código, repositorios ni detalles confidenciales.

**Formación** · Ingeniería en Sistemas Computacionales, Instituto Tecnológico Superior de Guanajuato (2014–2018). Fundamentos de pruebas de software basados en ISTQB (2025).

## 05 · Tecnologías

### Backend y datos

<img src="assets/tech/dotnet.svg" width="24" height="24" alt="C# / .NET" /> C# / .NET · <img src="assets/tech/nodedotjs.svg" width="24" height="24" alt="Node.js" /> Node.js · <img src="assets/tech/java.svg" width="24" height="24" alt="Java" /> Java · <img src="assets/tech/python.svg" width="24" height="24" alt="Python" /> Python · <img src="assets/tech/postgresql.svg" width="24" height="24" alt="PostgreSQL" /> PostgreSQL · <img src="assets/tech/microsoftsqlserver.svg" width="24" height="24" alt="SQL Server" /> SQL Server · <img src="assets/tech/entityframeworkcore.svg" width="24" height="24" alt="Entity Framework Core" /> Entity Framework Core

### Web y móvil

<img src="assets/tech/typescript.svg" width="24" height="24" alt="TypeScript" /> TypeScript · <img src="assets/tech/angular.svg" width="24" height="24" alt="Angular" /> Angular · <img src="assets/tech/react.svg" width="24" height="24" alt="React Native" /> React Native · <img src="assets/tech/expo.svg" width="24" height="24" alt="Expo" /> Expo

### Infraestructura y herramientas

<img src="assets/tech/githubactions.svg" width="24" height="24" alt="GitHub Actions" /> GitHub Actions · <img src="assets/tech/docker.svg" width="24" height="24" alt="Docker" /> Docker · <img src="assets/tech/amazonwebservices.svg" width="24" height="24" alt="AWS" /> AWS · <img src="assets/tech/blender.svg" width="24" height="24" alt="Blender" /> Blender

[Procedencia y licencias de iconos](assets/tech/README.md)

[Conecta conmigo en LinkedIn](https://www.linkedin.com/in/jidis/)

[HTML del portafolio (archivo fuente)](portafolio-es.html)
