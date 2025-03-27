# 📌 Pruebas Funcionales

Las siguientes pruebas verifican el correcto ingreso y salida de datos en la calculadora sin operadores aritméticos.

| **ID**   | **Descripción**                                         | **Datos de Entrada**            | **Salida Esperada**           | **Estado** |
|----------|---------------------------------------------------------|---------------------------------|------------------------------|------------|
| PF01     | Ingreso de operación válida                            | `suma`                          | Solicita dos números         | ✅         |
| PF02     | Ingreso de operación inválida                          | `potencia`                      | Mensaje de error             | ✅         |
| PF03     | Ingreso de números válidos                             | `5, 3`                          | Resultado correcto           | ✅         |
| PF04     | Ingreso de número negativo                             | `-4, 2`                         | Resultado correcto           | ✅         |
| PF05     | Ingreso de número cero                                 | `0, 10`                         | Resultado correcto           | ✅         |
| PF06     | Ingreso de caracteres no numéricos                     | `"a", "b"`                      | Mensaje de error             | ✅         |
| PF07     | División por cero                                       | `8, 0`                          | Mensaje de error             | ✅         |
| PF08     | Verificación de formato de salida                      | `10, 2`                         | "El resultado es: 5"         | ✅         |
| PF09     | Verificación de ciclo continuo                         | Realizar múltiples operaciones  | No reinicia el programa      | ✅         |
| PF10     | Finalización del programa                              | `salir`                         | Programa finaliza            | ✅         |


