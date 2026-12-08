# Jidis · Technical cases and career

[Back to visual profile](README.en.md)

## I build systems. I show how they work.

**Backend / Full Stack · C# / .NET · Node.js · Integrations · Software engineering**

I’m Ismael Díaz, a systems engineer with more than seven years of professional experience. I design APIs, integrations and applications with particular attention to failures, data and delivery quality. Explore the engineering decisions behind my personal projects.

[LinkedIn](https://www.linkedin.com/in/jidis/) · [Versión en español](README.md) · [Engineering casebook](https://github.com/Jigdis/muestras-de-codigo)

| Experience | Explorable cases | Focus |
| --- | --- | --- |
| **7+ years** | **09** | Evidence, reliability and delivery |

## 01 · Personal projects

Original code and reconstructions are identified. Each case has explicit scope and public links.

### 01 · Rutli — Prevent duplicate submissions when a response is lost

**Problem:** A network interruption must not create two transit reports.  
**Decision:** Keep the exact request and idempotency key on the client; perform the server write within a transaction.  
**Evidence:** Pilot excerpts and runnable reconstruction. The test illustrates retry behavior, not a production availability metric.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/) · [Original flow](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/extractos-del-piloto.md) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/01-rutli/idempotencia.test.mjs)

### 02 · SpatialyX — Process 3D files without confusing success and failure

**Problem:** A duplicate job or partial result must not appear successfully processed.  
**Decision:** Model explicit transitions, deterministic queue ordering and decoupled persistence with defensive copies.  
**Evidence:** Three complete original modules. Strict compilation and 5/5 local excerpt tests with synthetic data. Real Blender execution and durability are out of scope.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/) · [Domain](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/domain/processing-job.ts) · [Queue](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/infrastructure/in-memory-processing-job-queue.ts) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/07-spatialyx/flow.test.cjs)

### 03 · Operion — Version artifacts without losing history

**Problem:** A new revision must not erase history or allow cross-organization reads.  
**Decision:** Separate artifact versioning from byte storage and check organization scope.  
**Evidence:** Complete service and adapter; version and isolation tests available. No production-use or security-certification claim.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/) · [Service](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/artifact-service.ts) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/05-operion/artifact-service.test.ts)

### 04 · OptimizarRed — Separate evidence from inference

**Problem:** A network observation alone is not enough to establish a root cause.  
**Decision:** Represent topology, evaluate findings by evidence and aggregate time series.  
**Evidence:** Three original modules and topology, diagnostic and aggregation tests. The real network is not disclosed.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/) · [Topology](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/build-topology.ts) · [Rules](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/evaluate.ts) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/04-optimizarred/optimization.test.ts)

### 05 · Rutli · CI/CD — Build only when binary identity changes

**Problem:** Repeating Gradle and environment setup in every job consumes time without adding coverage.  
**Decision:** Identify the APK by build inputs and verify digest, signature, ABI and sources before reuse. Preserve functional checks and isolated PostGIS.  
**Evidence:** Historical measurement: 5 s HIT restore, 7 min 31 s job; a separate run failed during accessibility preparation. Neither averages nor guaranteed savings.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/) · [APK action](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/qa-packaged-android.action.yml) · [Android QA](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/p2-android-qa.yml) · [Measurements](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/06-ci-cd/README.md)

### 06 · Rutli · Blender QA — Find defects a final image can hide

**Problem:** A correct final pose can hide motion drift or an export from a different revision.  
**Decision:** Measure displacement throughout the motion; separate rig QA, NPR shading and manifest verification.  
**Evidence:** Original excerpts and artifact-integrity tests. The character’s final appearance is not presented as approved.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/) · [Shader and rig](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/extracto-blender.md) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/02-render-qa/test_manifest.py)

### 07 · Conciliación — Explain a balance discrepancy

**Problem:** Period transactions can reconcile while the opening balance still differs from the prior close.  
**Decision:** Separate period closing, cross-period continuity and missing evidence.  
**Evidence:** Explicit reconstruction with synthetic data and rule tests. No real financial information.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/) · [Rules](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/periods.py) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/957382d029261892782c96489dd7a25d0d9cbcbc/03-conciliacion/test_periods.py)

### 08 · Nómina · PEI — Reduce manual review of downloaded files

**Problem:** Batch downloads need checks for expected files.  
**Decision:** Organize the solution into layers and separate file validation from portal interaction.  
**Evidence:** Public code and synthetic tests; the recovery handler contains a simulation. No claim of real recovery and no personal data disclosed.

[Five .NET modules walkthrough](https://github.com/Jigdis/muestras-de-codigo/tree/6d122f06952bda954c299d64faca7b946d5910df/09-nomina) · [File validation](https://github.com/Jigdis/nomina-downloader-pei-gto/blob/1b54a4726616eac9d32982363fe90104e708c420/src/NominaDownloaderPEIGTO.Infrastructure/Services/FileValidationService.cs) · [Tests](https://github.com/Jigdis/nomina-downloader-pei-gto/blob/1b54a4726616eac9d32982363fe90104e708c420/tests/NominaDownloaderPEIGTO.Tests/Infrastructure/Services/FileValidationServiceTests.cs)

### 09 · Personal tooling — Validate documentation and structured requests before processing

**Problem:** Bilingual changes can leave untranslated paths; free-form requests are not yet authorized inputs.  
**Decision:** Separate path and link validation from extraction of a single JSON object, without executing its contents.  
**Evidence:** Two complete scripts and 11/11 local tests with synthetic data. No claim of semantic validation, ATS scoring, or application submission.

[Full case](https://github.com/Jigdis/muestras-de-codigo/tree/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling) · [Validator](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/check_bilingual.py) · [Extractor](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/issue_vacancy.py) · [Tests](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/test_bilingual.py) · [Extractor tests](https://github.com/Jigdis/muestras-de-codigo/blob/7dd778f95187d4775ae087762dbd8813599260b0/08-profile-tooling/scripts/test_issue_vacancy.py)

### DocuFlow · personal prototype

Document management and approval flows in .NET, separating API, application, domain and infrastructure. Development implementation identified; production readiness is not claimed. No validated public sample yet.

## 02 · Independent open-source contribution

### dumbtv

My launcher recovery policy class: bounded to two retries, window-aware cancellation and 16/16 local Java checks. Not a wholly self-authored project; MIT license and attribution retained. No device test. [Code, tests and provenance](https://github.com/Jigdis/muestras-de-codigo/tree/6d122f06952bda954c299d64faca7b946d5910df/contribuciones/dumbtv).

## 03 · AI-assisted engineering

Specify → implement → review → verify. In personal projects I constrain permissions, define acceptance criteria, separate implementation from review, and run checks before accepting an increment. I use GitHub Copilot, ChatGPT, Codex, Claude, OpenCode and Pi/Gentle AI according to context.

## 04 · Professional experience

| Organization and period | Professional contribution |
| --- | --- |
| **Buzzword** · .NET Backend · Dec 2023–present | Integrations, asynchronous processing, modernization and automation for financial and document processes. |
| **IEEG** · .NET Full Stack · May 2022–Aug 2026 | Systems supporting electoral and administrative processes, digitization and document management. |
| **Emissary** · Full Stack · Jan–Apr 2023 | APIs, integrations and visualization supporting logistics operations. |
| **CECyTE Guanajuato** · Web Full Stack · Aug 2019–May 2022 | Digitization of education processes, web application development, monitoring and maintenance. |

Employment history is strictly curricular: no code, repositories or confidential details.

**Education** · Computer Systems Engineering, Instituto Tecnológico Superior de Guanajuato (2014–2018). Software testing fundamentals based on ISTQB (2025).

## 05 · Technologies

### Backend and data

<img src="assets/tech/dotnet.svg" width="24" height="24" alt="C# / .NET" /> C# / .NET · <img src="assets/tech/nodedotjs.svg" width="24" height="24" alt="Node.js" /> Node.js · <img src="assets/tech/java.svg" width="24" height="24" alt="Java" /> Java · <img src="assets/tech/python.svg" width="24" height="24" alt="Python" /> Python · <img src="assets/tech/postgresql.svg" width="24" height="24" alt="PostgreSQL" /> PostgreSQL · <img src="assets/tech/microsoftsqlserver.svg" width="24" height="24" alt="SQL Server" /> SQL Server · <img src="assets/tech/entityframeworkcore.svg" width="24" height="24" alt="Entity Framework Core" /> Entity Framework Core

### Web and mobile

<img src="assets/tech/typescript.svg" width="24" height="24" alt="TypeScript" /> TypeScript · <img src="assets/tech/angular.svg" width="24" height="24" alt="Angular" /> Angular · <img src="assets/tech/react.svg" width="24" height="24" alt="React Native" /> React Native · <img src="assets/tech/expo.svg" width="24" height="24" alt="Expo" /> Expo

### Infrastructure and tooling

<img src="assets/tech/githubactions.svg" width="24" height="24" alt="GitHub Actions" /> GitHub Actions · <img src="assets/tech/docker.svg" width="24" height="24" alt="Docker" /> Docker · <img src="assets/tech/amazonwebservices.svg" width="24" height="24" alt="AWS" /> AWS · <img src="assets/tech/blender.svg" width="24" height="24" alt="Blender" /> Blender

[Icon sources and licenses](assets/tech/README.md)

[Connect on LinkedIn](https://www.linkedin.com/in/jidis/)

[Portfolio HTML (source file)](portafolio-en.html)
