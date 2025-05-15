 Herramienta seleccionada: Pylint
 Justificación de elección

Para garantizar la calidad del código y detectar errores antes de la ejecución, se eligió Pylint como herramienta de análisis estático. Esta decisión se basa en los siguientes criterios:

    Cobertura completa: Pylint detecta errores comunes como variables sin uso, imports innecesarios, errores de sintaxis y lógica, uso incorrecto de tipos y estructuras de control.

    Cumplimiento de estándares: Refuerza las convenciones del estilo Python (PEP8) y ayuda a mantener una base de código limpia y uniforme.

    Configurabilidad: Permite personalizar las reglas según los acuerdos del equipo (por ejemplo, activar modo estricto o deshabilitar ciertos chequeos específicos).

    Puntaje de calidad: Genera una puntuación cuantitativa sobre la calidad del código, útil para monitorear mejoras o regresiones.

    Integración con CI/CD: Fácil de integrar con pipelines de automatización como GitHub Actions, GitLab CI, Travis CI, etc.

    Compatibilidad con editores: Soporte completo en VS Code, PyCharm y otros IDEs para análisis en tiempo real.

Configuración recomendada

Inicialmente, se está utilizando la configuración por defecto de Pylint, con planes de personalización en un archivo .pylintrc para activar un modo estricto que refuerce reglas clave.

Resultados:

Nombres de clase deben usar PascalCase

class companyService:

⚠️ Error Pylint: invalid-name (C0103)
✅ Sugerencia:

class CompanyService:

Métodos sin decorador @staticmethod o @classmethod
Todos los métodos definidos no usan self ni cls, por lo tanto deberían tener @staticmethod, o cambiarse a métodos de instancia si usarán self.

⚠️ Error Pylint: no-self-use (R0201)

✅ Solución:

@staticmethod
def createCompanyWithUser(...)

Tipos incorrectos en las anotaciones

def deleteCompanies(id : uuid):

⚠️ uuid no es un tipo, debe usarse uuid.UUID
✅ Corrección:

def delete_companies(id: uuid.UUID):

Variables con nombres en CamelCase
Ejemplo:

companyUpdate = ...

⚠️ Error Pylint: invalid-name (C0103)
✅ Debe ser company_update

Módulos importados no utilizados
Si Product no se usa directamente, Pylint marcará esto:

from Models.products import Product  # unused-import

Archivos no contienen docstring al inicio
⚠️ Error Pylint: missing-module-docstring (C0114)

Con estos resultados pordemos hacer las modificaciones pertinentes y avanzar en el proyecto con las mejores practicas a continuacion se presenta un resumen de la calidad de software:

<html><body>
<!--StartFragment--><html><head></head><body>
Criterio | Cumplido
-- | --
Se usa una herramienta de análisis estático documentada | ✅
Se justifica su elección y se describen sus ventajas | ✅
Se detectan y documentan errores comunes con sugerencias de corrección | ✅
Falta por aplicar una configuración personalizada (.pylintrc) se hace la prueba con la configuracion pro defecto  | ⚠️
Se hace seguimiento de estilo, errores y convenciones | ✅
El formateo automático con herramientas como Black está considerado | ⚠️

</body></html><!--EndFragment-->
</body>
</html>

