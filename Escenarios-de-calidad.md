## Escenarios de Calidad

### 🚀 **Escenario 1: Eficiencia y Rendimiento**
| **Atributo de Calidad** | Eficiencia |
|-------------------------|-----------|
| **Fuente** | Usuario ejecutando operaciones en la calculadora |
| **Estimulación** | El usuario ingresa dos números y selecciona una operación |
| **Respuesta** | El programa devuelve el resultado en menos de 2 segundos |
| **Medida** | El tiempo de ejecución de la operación debe ser menor a 2 segundos |

---

### 🔧 **Escenario 2: Modularidad y Extensibilidad**
| **Atributo de Calidad** | Mantenibilidad |
|-------------------------|---------------|
| **Fuente** | Desarrollador agregando nuevas operaciones matemáticas |
| **Estimulación** | Se agrega una nueva función sin modificar las funciones existentes |
| **Respuesta** | La nueva operación se integra sin afectar la funcionalidad previa |
| **Medida** | La modificación no debe generar errores en las operaciones ya implementadas |

---

### ⚠️ **Escenario 3: Manejo de Errores y Robustez**
| **Atributo de Calidad** | Robustez |
|-------------------------|---------|
| **Fuente** | Usuario ingresando datos no válidos (texto en vez de números, división por cero, etc.) |
| **Estimulación** | El usuario proporciona una entrada inválida |
| **Respuesta** | El programa muestra un mensaje de error y solicita una nueva entrada sin fallar |
| **Medida** | La calculadora no debe cerrarse inesperadamente y debe manejar los errores correctamente |

---

### ⭐ **Escenario 4: Interfaz de Usuario Clara e Intuitiva**
| **Atributo de Calidad** | Usabilidad |
|-------------------------|-----------|
| **Fuente** | Usuario utilizando la calculadora |
| **Estimulación** | El usuario realiza una operación matemática |
| **Respuesta** | Se muestran mensajes claros y entendibles sobre el proceso y el resultado |
| **Medida** | El usuario no necesita instrucciones externas para comprender cómo operar el programa |

---

### 🌎 **Escenario 5: Portabilidad y Compatibilidad**
| **Atributo de Calidad** | Portabilidad |
|-------------------------|-------------|
| **Fuente** | Usuario ejecutando el programa en distintos entornos |
| **Estimulación** | El usuario intenta ejecutar la calculadora en Python 3.6 o superior |
| **Respuesta** | El programa se ejecuta sin errores en diferentes versiones de Python |
| **Medida** | Debe funcionar correctamente en cualquier entorno con Python 3.6 o superior |

---

