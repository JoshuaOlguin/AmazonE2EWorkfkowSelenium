# Amazon E2E Workflow con Selenium

Automatización de pruebas E2E para el flujo de compras de Amazon con .NET 8, C#, NUnit y Selenium WebDriver.

Las pruebas buscan un producto, seleccionan el primer resultado disponible, comparan el precio en la página de resultados y en la página de detalle, agregan el producto al carrito, verifican el contador y el subtotal, y finalmente vacían el carrito.

## Tecnologías

- .NET 8
- C#
- NUnit 4
- Selenium WebDriver 4
- ChromeDriver
- GitHub Actions
- OpenTelemetry y Azure Application Insights

## Flujo automatizado

El proyecto valida dos escenarios de compra:

1. Xbox Series X 1TB
2. PlayStation 5 Disc Edition Console

Para cada escenario se ejecutan las siguientes comprobaciones:

- Acceso a `https://www.amazon.com/`
- Gestión de mensajes informativos de la página de inicio
- Búsqueda del producto
- Validación del título de la página de resultados
- Selección del primer resultado con precio disponible
- Comparación del precio entre resultados, detalle y carrito
- Incorporación del producto al carrito
- Verificación del contador del carrito
- Eliminación del producto
- Confirmación de que el carrito quedó vacío

## Arquitectura

La solución aplica el patrón Page Object:

```text
Framework/          Configuración del ciclo de vida y WebDriver
Models/             Modelos de datos de pruebas
Pages/              Page Objects de Amazon
TestData/           Datos de pruebas en formato JSON
Tests/              Casos de prueba NUnit
Utilities/          Utilidades comunes y lectura de archivos
.github/workflows/  Ejecución automática y manual en GitHub Actions
```

## Requisitos

- Windows para seguir la configuración actual del proyecto
- .NET SDK 8.0
- Google Chrome
- ChromeDriver compatible con la versión instalada de Chrome

Selenium.WebDriver.ChromeDriver se agrega como dependencia del proyecto, por lo que normalmente no es necesario instalar ChromeDriver por separado.

## Ejecución local

Clona el repositorio y ejecuta:

```bash
git clone https://github.com/JoshuaOlguin/AmazonE2EWorkfkowSelenium.git
cd AmazonE2EWorkfkowSelenium
dotnet restore AutomatedScript.sln
dotnet build AutomatedScript.sln --configuration Release
dotnet test AutomatedScript.sln --configuration Release --no-build
```

Las pruebas se ejecutan con una ventana visible de Chrome en el entorno local.

Para ejecutar en modo headless, puedes establecer `CI=true` antes de iniciar las pruebas:

```powershell
$env:CI="true"
dotnet test AutomatedScript.sln --configuration Release --no-build
Remove-Item Env:CI
```

## Reportes y capturas

Cuando una prueba falla, el framework crea una captura de pantalla en:

```text
TestResults/Screenshots/
```

La captura se adjunta al contexto de NUnit y el workflow de GitHub Actions la publica como artefacto.

Para generar resultados TRX:

```bash
dotnet test AutomatedScript.sln --configuration Release --no-build --logger "trx;LogFileName=TestResults.trx;OutputDirectory=TestResults"
```

El archivo de resultados se genera en `TestResults/TestResults.trx`.

## Ejecución en GitHub Actions

El workflow automático se ejecuta en `push` y `pull_request` sobre las ramas `Master` y `main`.

También existe un workflow manual, disponible desde **Actions > Run Manually NUnit and Selenium Tests and Test Result Visualization**, que permite seleccionar la rama a probar.

Ambos workflows:

- Utilizan Windows y .NET 8
- Ejecutan las pruebas de Selenium en Chrome headless
- Generan resultados NUnit en formato TRX
- Guardan capturas de pantalla de las pruebas fallidas
- Publican los resultados y capturas como artefactos
