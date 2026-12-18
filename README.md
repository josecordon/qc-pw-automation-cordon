# SauceDemo: pruebas automatizadas del flujo de compra

Trabajo práctico integrador desarrollado sobre la suite del curso con
**Playwright y TypeScript**. Las pruebas recorren [SauceDemo](https://www.saucedemo.com/)
desde el inicio de sesión hasta la confirmación de compra, e incluyen la
verificación de los enlaces sociales del footer.

La implementación combina **Page Object Model (POM)** para las interacciones,
**fixtures** para la preparación de las pruebas y **Data Driven Testing** para
ejecutar escenarios definidos mediante datos. Los bloques `test.step()` organizan
las acciones y validaciones en el reporte.

## Qué cubre la suite

| Área | Comprobaciones |
| --- | --- |
| Autenticación | Acceso válido y mensajes de error de login usando los escenarios existentes. |
| Inventario | Productos disponibles, ordenamiento por nombre y precio, y acceso al detalle. |
| Carrito | Agregado y eliminación de productos, cantidad de artículos y contenido esperado. |
| Checkout | Tres escenarios JSON con combinaciones y clientes distintos; productos en carrito y resumen, subtotal, impuesto, total y pantalla de confirmación. |
| Redes sociales | Destinos de X, Facebook y LinkedIn, apertura de otra pestaña, cierre y regreso a SauceDemo. |

Los enlaces sociales se comprueban mediante su `href`, `target` y apertura de
pestaña. No se valida el contenido ni se exige una URL final de los sitios externos.
Las expectativas sociales se mantienen en una tabla tipada dentro del spec;
los datos de compra se leen del JSON mediante el provider existente.

El alcance del TP se limita a SauceDemo. Las secciones de Booking y Practice
pertenecen a otros ejercicios del repositorio. No se incluyen pagos reales,
pruebas de carga, despliegues ni una matriz de navegadores.

## Organización del código

Vista de los archivos principales de SauceDemo; se agrupan las secciones ajenas
al trabajo para facilitar la lectura.

```text
.
├── .github/
│   └── workflows/
│       └── playwright.yml                  # Ejecución de SauceDemo en GitHub Actions
├── data/
│   ├── saucedemo-login-scenarios.json       # Casos de autenticación
│   ├── saucedemo-checkout-scenarios.json    # Productos, clientes e importes esperados
│   └── ...                                 # Datos de otros ejercicios
├── pages/
│   ├── saucedemo/
│   │   ├── SauceLoginPage.ts                # Acceso a la aplicación
│   │   ├── SauceHeader.ts                   # Cabecera y navegación compartida
│   │   ├── SauceInventoryPage.ts            # Catálogo y selección de productos
│   │   ├── SauceProductDetailPage.ts        # Detalle individual
│   │   ├── SauceCartPage.ts                 # Carrito de compras
│   │   ├── SauceCheckoutInformationPage.ts  # Datos del comprador
│   │   ├── SauceCheckoutOverviewPage.ts     # Resumen del pedido
│   │   ├── SauceCheckoutComplete.ts         # Confirmación de compra
│   │   └── SauceSocialLinksPage.ts          # Enlaces sociales del footer
│   ├── booking/                            # Ejercicios fuera del alcance del TP
│   └── practice/                           # Ejercicios fuera del alcance del TP
├── tests/
│   ├── fixtures/
│   │   └── saucedemo.fixture.ts             # Preparación reutilizable de sesiones
│   ├── saucedemo/
│   │   ├── SauceDemoClase6Test.spec.ts      # Pruebas de login
│   │   ├── SauceDemoInventory.spec.ts       # Pruebas del inventario
│   │   ├── SauceDemoCheckoutTest.spec.ts    # Carrito y compras basadas en JSON
│   │   └── SauceDemoSocialLinks.spec.ts     # Una prueba por red social
│   └── practice/                           # Otros ejercicios
├── utils/
│   ├── saucedemo/
│   │   ├── loginScenarioProvider.ts         # Lectura y validación de datos de login
│   │   └── checkoutScenarioProvider.ts      # Lectura y validación de compras
│   ├── booking/
│   └── practice/
├── docs/                                   # Guías de apoyo del proyecto
├── uml/                                    # Diagramas
├── playwright.config.ts                    # Navegador, reporte y opciones de CI
├── tsconfig.json                           # Configuración de TypeScript
├── package.json                            # Dependencias y scripts npm
├── package-lock.json                       # Versiones para instalación reproducible
└── README.md
```

## Preparación y ejecución local

Se necesita Node.js con npm. Ejecutar los comandos desde la raíz del proyecto.

```sh
npm ci
npx playwright install chromium
npx playwright test tests/saucedemo --project=chromium
npx playwright show-report
```

Para trabajar con un spec en particular o revisar sus pasos en modo UI:

```sh
# Carrito y checkout
npx playwright test tests/saucedemo/SauceDemoCheckoutTest.spec.ts

# Redes sociales
npx playwright test tests/saucedemo/SauceDemoSocialLinks.spec.ts

# Modo interactivo para las pruebas de SauceDemo
npx playwright test tests/saucedemo --ui
```

También está disponible `npm run test:saucedemo`, que selecciona las pruebas
con la etiqueta `@saucedemo`. El comando de CI selecciona directamente la carpeta.

El reporte local se genera en `playwright-report/`. Esa carpeta y `test-results/`
son salidas de ejecución ignoradas por Git y pueden reemplazarse al volver a
ejecutar las pruebas; conviene copiarlas si se necesita conservar una evidencia.

## Datos y repetibilidad

En PowerShell, si la politica de scripts bloquea los wrappers `.ps1`, usar
`npm.cmd` y `npx.cmd` en lugar de `npm` y `npx`.

Los escenarios de checkout estan en `data/saucedemo-checkout-scenarios.json`.
El provider existente carga los registros en el orden del archivo y genera las
pruebas con sus productos, clientes e importes esperados. No hay seleccion
aleatoria; cada prueba utiliza una sesion independiente. La ejecucion paralela
local puede cambiar el orden de finalizacion. En CI se utiliza un worker.

## Verificación antes del merge

Al abrir o reabrir un Pull Request hacia `development`, o subir nuevos commits
a su rama de origen, GitHub Actions ejecuta [SauceDemo Tests](.github/workflows/playwright.yml).
El workflow instala las dependencias con `npm ci` y ejecuta únicamente
`tests/saucedemo` en Chromium. También corre al hacer push a `development`.
Los filtros conservan la compatibilidad con `develop`, `main` y `master`.

1. Abrí el PR desde tu rama de trabajo con `development` como base.
2. En **Checks**, verificá que **SauceDemo Chromium** haya pasado para el último cambio
   antes de fusionar. Si falla, corregí el problema y subí otro commit al mismo PR.
3. En **Actions**, abrí la ejecución y descargá **playwright-report** desde **Artifacts**.
   Descomprimí el archivo y ejecutá `npx playwright show-report ruta/al/reporte`
   indicando la carpeta que contiene `index.html`.

El reporte se conserva durante 30 días. Si falla una prueba, el check queda en rojo
y el workflow intenta publicar el HTML igualmente, salvo que se cancele la ejecución.
La regla que exige el check para integrar en `development` se configura en GitHub
por separado del archivo YAML.

### Evidencia de ejecución

La [ejecución de GitHub Actions del commit `00e90ba`](https://github.com/josecordon/qc-pw-automation-cordon/actions/runs/50330026006)
se inició por un push a `development`. Pasaron las pruebas de SauceDemo en Chromium
y se publicó el artefacto `playwright-report`. Cada PR tiene su propio resultado
en la pestaña **Checks**.
