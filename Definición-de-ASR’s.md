# Definición de ASR’s (Arquitectural Significant Requirements - Requerimientos Significativos de Arquitectura)
Los ASR’s son aquellos requerimientos que impactan directamente en las decisiones de diseño y arquitectura del software. Para la calculadora sin operadores aritméticos, estos son los ASR’s clave:

**1. Eficiencia y Rendimiento** 🚀
* Descripción: El sistema debe procesar cada operación matemática en menos de 2 segundos, asegurando una ejecución rápida.
* Impacto: Afecta la elección de estructuras de datos y algoritmos eficientes para realizar cálculos sin operadores aritméticos.
* Relacionado con: (RNF2)

**2. Modularidad y Extensibilidad** 🔧
* Descripción: La arquitectura del software debe permitir la adición de nuevas operaciones matemáticas sin modificar el código existente.
* Impacto: Se debe diseñar una estructura basada en funciones o clases con una clara separación de responsabilidades.
* Relacionado con: (RF7, RNF3)

**3. Manejo de Errores y Robustez** ⚠️
* Descripción: El programa debe manejar correctamente errores de entrada, evitando fallos por valores inválidos o divisiones por cero.
* Impacto: Afecta la implementación de validaciones de entrada y estructuras de control de errores.
* Relacionado con: (RNF4)

**4. Interfaz de Usuario Clara e Intuitiva** ⭐
* Descripción: La interacción con el usuario debe ser fluida, con mensajes comprensibles y sin pausas innecesarias.
* Impacto: Define el flujo del programa y la manera en que se muestra la información al usuario.
* Relacionado con: (RNF1, RNF6)

**5. Portabilidad y Compatibilidad** 🌎
* Descripción: El sistema debe ser compatible con Python 3.6 o superior, permitiendo su ejecución en diferentes entornos.
* Impacto: Afecta la elección de dependencias y herramientas utilizadas en el desarrollo.
* Relacionado con: (RNF5)

