# 📌 Plan de Pruebas Unitarias

| **ID**   | **Operación**    | **Caso de Prueba**                          | **Datos de Entrada**   | **Salida Esperada** | **Estado** |
|----------|----------------|---------------------------------------------|-----------------------|--------------------|------------|
| PU01     | Suma           | Sumar dos números positivos                | `5, 3`                | `8`                | ✅         |
| PU02     | Suma           | Sumar número positivo y negativo           | `7, -2`               | `5`                | ✅         |
| PU03     | Suma           | Sumar cero con otro número                 | `0, 10`               | `10`               | ✅         |
| PU04     | Suma           | Sumar números grandes                      | `1000000, 2000000`    | `3000000`          | ✅         |
| PU05     | Resta          | Restar dos números positivos               | `8, 5`                | `3`                | ✅         |
| PU06     | Resta          | Restar número negativo de positivo         | `10, -3`              | `13`               | ✅         |
| PU07     | Resta          | Restar cero                                 | `9, 0`                | `9`                | ✅         |
| PU08     | Resta          | Restar con resultado negativo              | `4, 7`                | `-3`               | ✅         |
| PU09     | Multiplicación | Multiplicar dos números positivos          | `4, 3`                | `12`               | ✅         |
| PU10     | Multiplicación | Multiplicar por cero                       | `5, 0`                | `0`                | ✅         |
| PU11     | Multiplicación | Multiplicar por -1                         | `7, -1`               | `-7`               | ✅         |
| PU12     | Multiplicación | Multiplicar dos números negativos          | `-3, -3`              | `9`                | ✅         |
| PU13     | División       | Dividir dos números positivos              | `10, 2`               | `5`                | ✅         |
| PU14     | División       | División con número negativo               | `8, -2`               | `-4`               | ✅         |
| PU15     | División       | División entre 1                           | `15, 1`               | `15`               | ✅         |
| PU16     | División       | División por cero (debe manejar error)     | `7, 0`                | `Error`            | ✅         |


