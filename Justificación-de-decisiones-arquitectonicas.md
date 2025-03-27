### **Justificación de Decisiones Arquitectónicas**  

El diseño de la **calculadora sin operadores aritméticos** se basa en principios de modularidad, eficiencia y usabilidad. A continuación, se justifican las principales decisiones arquitectónicas tomadas:  

---

### **1️⃣ Uso de Algoritmos Alternativos en Lugar de Operadores Aritméticos**  
🔹 **Decisión:** Implementar las operaciones matemáticas utilizando estructuras lógicas y algoritmos basados en sumas repetitivas, restas sucesivas, desplazamientos de bits, entre otros.  
🔹 **Justificación:** Se debe cumplir con el requisito de **no usar operadores aritméticos (+, -, *, /)**, lo que obliga a implementar métodos alternativos que respeten la lógica matemática.  

---

### **2️⃣ Diseño Modular con Funciones Específicas**  
🔹 **Decisión:** Implementar cada operación matemática en una función independiente dentro de un módulo.  
🔹 **Justificación:**  
✅ Facilita la **mantenibilidad** y permite la adición de nuevas operaciones sin afectar las existentes.  
✅ Sigue buenas prácticas de **programación modular**, cumpliendo con (RNF3).  
✅ Permite realizar **pruebas unitarias** de cada operación de manera independiente.  

---

### **3️⃣ Uso de un Bucle Interactivo para la Ejecución Continua**  
🔹 **Decisión:** Implementar un **bucle while** que permita realizar múltiples operaciones sin reiniciar el programa.  
🔹 **Justificación:**  
✅ Mejora la **experiencia del usuario** (RNF1), evitando interrupciones innecesarias.  
✅ Permite una interacción fluida y mantiene la ejecución del programa hasta que el usuario decida salir (RF5, RF6).  

---

### **4️⃣ Validación y Manejo de Errores en la Entrada de Datos**  
🔹 **Decisión:** Implementar validaciones en la entrada de datos para evitar fallos en la ejecución.  
🔹 **Justificación:**  
✅ Evita errores por ingreso de caracteres no numéricos o valores no permitidos.  
✅ Maneja correctamente excepciones como **división por cero**, asegurando la **robustez** del sistema (RNF4).  

---

### **5️⃣ Compatibilidad con Python 3.6 o Superior**  
🔹 **Decisión:** Escribir el código utilizando sintaxis compatible con Python 3.6 o versiones superiores.  
🔹 **Justificación:**  
✅ Garantiza la **portabilidad** del programa en distintos entornos (RNF5).  
✅ Evita el uso de características exclusivas de versiones más recientes que puedan afectar la compatibilidad.  

---

Estas decisiones aseguran que el sistema sea **eficiente, modular, robusto y fácil de usar**, cumpliendo con los requerimientos funcionales y no funcionales establecidos. 🚀  

Si necesitas que lo organice en una tabla para GitHub, dime. 😊