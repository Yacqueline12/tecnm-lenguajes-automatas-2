# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar esta actividad manualmente, tuve dificultad para identificar cuándo una operación podía simplificarse sin modificar su resultado. Primero tuve que distinguir entre los valores que eran números y los que representaban variables, ya que no todas las expresiones se pueden resolver durante la compilación.
- También tuve que considerar situaciones especiales, como la división entre cero, porque no sería correcto intentar calcular una operación que puede provocar un error. Otro detalle fue cuidar que los números se reconocieran completos y no solamente por su primera parte. Por ejemplo, un texto como 12abc no debe interpretarse como si fuera el número 12.
- Para resolverlo organicé las condiciones directamente dentro de la función plegar(), utilizando comparaciones y conversiones numéricas para decidir si debía calcular la operación, aplicar una identidad algebraica o conservar la expresión original.
---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando una actividad de Lenguajes y Autómatas II sobre optimización local de código intermedio. Necesito simplificar instrucciones TAC cuando existen valores constantes o identidades algebraicas que permiten reducir operaciones.

Rol: quiero que actúes como un programador con experiencia en lenguaje C, compiladores y optimización de expresiones aritméticas.

Especificación: necesito desarrollar una función llamada plegar() que reciba el destino, la capacidad del buffer, el nombre del resultado, el operador y dos operandos.

La función debe cumplir lo siguiente:

- Calcular operaciones cuando ambos operandos sean números enteros completos.
- Resolver sumas, restas, multiplicaciones y divisiones.
- Aplicar las identidades x + 0 = x, x * 1 = x y x * 0 = 0.
- No realizar divisiones entre cero.
- Conservar las operaciones que no puedan simplificarse.
- Validar los parámetros y evitar desbordamientos numéricos.
- Respetar exactamente la firma de api_sesion28.h.

Quiero que utilices funciones auxiliares para separar la conversión de números, la evaluación de las operaciones y la generación de instrucciones. No utilices una estructura igual a una solución manual que resuelva todo directamente dentro de una sola función.

Output: entrégame el código completo para ia_sesion28_c.c, utilizando bibliotecas estándar de C, con comentarios explicativos. No incluyas main() y asegúrate de que pueda compilarse con -std=c11 -Wall -Wextra -Werror.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion28_c.c
/* ia_sesion28_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion28.h. No puede traer main().
 */

#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <limits.h>

/* Convierte un texto en entero y comprueba que sea valido */
static int leer_entero(const char *texto, long *valor) {
    char *final;
    long numero;

    if (texto == NULL || texto[0] == '\0') {
        return 0;
    }

    errno = 0;
    numero = strtol(texto, &final, 10);

    if (errno == ERANGE || *final != '\0') {
        return 0;
    }

    *valor = numero;
    return 1;
}

/* Construye la instruccion original */
static void conservar(char *dst, int cap,
                      const char *res, const char *op,
                      const char *a, const char *b) {
    snprintf(dst, (size_t)cap, "%s = %s %s %s",
             res, a, op, b);
}

/* Comprueba y calcula una operacion entre constantes */
static int calcular(const char *op, long a, long b,
                    long *salida) {
    long double calculo;

    if (strcmp(op, "+") == 0) {
        calculo = (long double)a + (long double)b;
    }
    else if (strcmp(op, "-") == 0) {
        calculo = (long double)a - (long double)b;
    }
    else if (strcmp(op, "*") == 0) {
        calculo = (long double)a * (long double)b;
    }
    else if (strcmp(op, "/") == 0) {
        if (b == 0 || (a == LONG_MIN && b == -1)) {
            return 0;
        }

        *salida = a / b;
        return 1;
    }
    else {
        return 0;
    }

    if (calculo > (long double)LONG_MAX ||
        calculo < (long double)LONG_MIN) {
        return 0;
    }

    *salida = (long)calculo;
    return 1;
}

/* Busca simplificaciones algebraicas */
static int aplicar_identidad(const char *op,
                             const char *a,
                             const char *b,
                             int *tipo,
                             const char **valor) {

    *tipo = 0;
    *valor = NULL;

    if (strcmp(op, "+") == 0) {
        if (strcmp(b, "0") == 0) {
            *tipo = 1;
            *valor = a;
        }
        else if (strcmp(a, "0") == 0) {
            *tipo = 1;
            *valor = b;
        }
    }

    if (strcmp(op, "*") == 0) {
        if (strcmp(a, "0") == 0 || strcmp(b, "0") == 0) {
            *tipo = 2;
            *valor = "0";
        }
        else if (strcmp(a, "1") == 0) {
            *tipo = 1;
            *valor = b;
        }
        else if (strcmp(b, "1") == 0) {
            *tipo = 1;
            *valor = a;
        }
    }

    return *tipo != 0;
}

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b) {

    long numeroA;
    long numeroB;
    long resultado;
    int tipo;
    const char *simplificado;

    if (dst == NULL || cap <= 0) {
        return;
    }

    dst[0] = '\0';

    if (res == NULL || op == NULL || a == NULL || b == NULL) {
        return;
    }

    if (leer_entero(a, &numeroA) &&
        leer_entero(b, &numeroB)) {

        if (calcular(op, numeroA, numeroB, &resultado)) {
            snprintf(dst, (size_t)cap, "%s = %ld",
                     res, resultado);
        }
        else {
            conservar(dst, cap, res, op, a, b);
        }

        return;
    }

    if (aplicar_identidad(op, a, b, &tipo, &simplificado)) {
        if (tipo == 1 || tipo == 2) {
            snprintf(dst, (size_t)cap, "%s = %s",
                     res, simplificado);
        }
        return;
    }

    conservar(dst, cap, res, op, a, b);
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

                  === AUDITORIA SESION 28 - Plegado de constantes e identidades ===
          Caso                 esperado:              obtenido:              resultado
      [ 1] 3 + 5               esperado: _t0 = 8      obtenido: _t0 = 8         OK
      [ 2] 2 * 3               esperado: _t0 = 6      obtenido: _t0 = 6         OK
      [ 3] 7 - 10              esperado: _t0 = -3     obtenido: _t0 = -3        OK
      [ 4] x + 0               esperado: _t0 = x      obtenido: _t0 = x         OK
      [ 5] x + y (sin plegar)  esperado: _t0 = x + y  obtenido: _t0 = x + y     OK
      [ 6] 10 / 0 (no plegar)  esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0    OK

      RESULTADO: 6/6 pruebas superadas
      TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md


* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la solución generada por la inteligencia artificial, identifiqué que era importante comprobar que los operandos fueran números enteros completos y no aceptar conversiones parciales. Por ejemplo, una entrada como 12abc no debe considerarse una constante válida.
- También consideré necesario revisar los posibles desbordamientos aritméticos, porque una operación con valores demasiado grandes puede producir resultados incorrectos. Otro caso importante fue la división entre cero, donde la expresión debe mantenerse sin intentar realizar el cálculo.
- Para atender estos casos se utilizaron validaciones durante la conversión de los números, comprobaciones antes de realizar las operaciones y una condición para conservar la instrucción original cuando no fuera seguro optimizarla.
- Con esta revisión comprendí que no basta con reducir la cantidad de instrucciones; también es necesario garantizar que la optimización conserve el comportamiento del programa.

---
**Firma digital:** [Yacqueline12]
