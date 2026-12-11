# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, tuve dificultad para calcular correctamente la cantidad de bloques de memoria, especialmente cuando el espacio ocupado por los objetos no era divisible exactamente entre el tamaño del bloque. También tuve que cuidar el recorrido de la bitácora para distinguir las reservas de memoria (m) y las liberaciones (f), ya que una liberación sin una reserva previa debe considerarse un error. Para resolverlo, utilicé operaciones de división y residuo para calcular los bloques necesarios, y un contador para registrar las reservas que todavía no habían sido liberadas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 39 de la materia Lenguajes y Autómatas II. En esta actividad estoy aprendiendo a revisar el consumo de memoria del compilador mediante el cálculo de bloques de arena y el análisis de registros de reservas y liberaciones.

Rol: quiero que actúes como un ingeniero de software especializado en lenguaje C, administración de memoria y auditoría de compiladores.

Especificación: necesito implementar exactamente las siguientes funciones, respetando las firmas declaradas en `api_sesion39.h`:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

- bloques_arena() debe calcular cuántos bloques completos se necesitan para almacenar los objetos. Cada bloque se llena antes de solicitar otro y, si queda espacio sobrante, se cuenta el bloque completo. Si no hay objetos, debe devolver 0.
- fugas_en_log() debe recorrer una cadena con tokens separados por espacios. El token `m` representa una reserva de memoria y `f` representa una liberación. Debe devolver la cantidad de reservas que siguen pendientes.
- Si existen más liberaciones que reservas o aparece un token inválido, debe devolver -1.
- También debe validar los parámetros para evitar resultados incorrectos y desbordamientos.

Output: quiero que me entregues el código completo en C, sin incluir main(), respetando las firmas originales y utilizando únicamente bibliotecas estándar. Puedes organizar la solución con funciones auxiliares para facilitar su comprensión y mantenimiento. Incluye una explicación breve de cada función y su complejidad temporal y espacial. El código debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion39_c.c
/* ia_sesion39_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion39.h. No puede traer main().
 */
#include "api_sesion39.h"
#include <ctype.h>
#include <limits.h>
#include <stddef.h>

static int contar_evento(const char *inicio, size_t longitud,
                         int *pendientes) {
    if (longitud != 1) {
        return -1;
    }

    if (inicio[0] == 'm') {
        if (*pendientes == INT_MAX) {
            return -1;
        }
        (*pendientes)++;
        return 0;
    }

    if (inicio[0] == 'f') {
        if (*pendientes == 0) {
            return -1;
        }
        (*pendientes)--;
        return 0;
    }

    return -1;
}

int bloques_arena(int objetos, int tamano, int bloque) {
    long long total;
    long long resultado;

    if (objetos < 0 || tamano <= 0 || bloque <= 0) {
        return -1;
    }

    if (objetos == 0) {
        return 0;
    }

    total = (long long)objetos * tamano;

    resultado = total / bloque;

    if (total % bloque != 0) {
        resultado++;
    }

    if (resultado > INT_MAX) {
        return -1;
    }

    return (int)resultado;
}

int fugas_en_log(const char *log) {
    const char *inicio;
    const char *cursor;
    int pendientes = 0;

    if (log == NULL) {
        return -1;
    }

    cursor = log;

    while (*cursor != '\0') {
        while (*cursor != '\0' &&
               isspace((unsigned char)*cursor)) {
            cursor++;
        }

        if (*cursor == '\0') {
            break;
        }

        inicio = cursor;

        while (*cursor != '\0' &&
               !isspace((unsigned char)*cursor)) {
            cursor++;
        }

        if (contar_evento(inicio,
                          (size_t)(cursor - inicio),
                          &pendientes) != 0) {
            return -1;
        }
    }

    return pendientes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

            === AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
            Caso                         esperado:          obtenido:       resultado
    [ 1] bloques_arena(1000, 32, 4096)   esperado: 8        obtenido: 8         OK
    [ 2] bloques_arena(10, 32, 1024)     esperado: 1        obtenido: 1         OK
    [ 3] bloques_arena(0, 32, 4096)      esperado: 0        obtenido: 0         OK
    [ 4] fugas_en_log("m f")             esperado: 0        obtenido: 0         OK
    [ 5] fugas_en_log("m m f")           esperado: 1        obtenido: 1         OK
    [ 6] fugas_en_log("f")               esperado: -1       obtenido: -1        OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md


* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> > La IA omitió probar casos límite, como ingresar un token inválido, realizar una liberación sin una reserva previa o recibir un puntero nulo. Lo solucioné revisando el código y comprobando que se validen los eventos, que no se permitan más liberaciones que reservas y que se verifique el puntero antes de recorrer la bitácora. También consideré probar varios espacios entre los eventos para asegurar que se interpreten correctamente.

---
**Firma digital:** [Yacqueline12]
