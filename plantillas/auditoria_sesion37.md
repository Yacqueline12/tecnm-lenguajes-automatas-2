# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, una de las principales dificultades fue calcular correctamente el espacio que necesitaba el buffer para almacenar todas las instrucciones de ensamblador. También tuve que cuidar que cada instrucción terminara con un salto de línea y que la cadena reservara espacio para el terminador nulo. Otro problema fue evitar que el buffer se modificara cuando su capacidad fuera insuficiente. Para solucionarlo, utilicé `snprintf()` primero para calcular el tamaño necesario y después para escribir el contenido únicamente cuando existiera espacio suficiente.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando la Sesión 37 de Lenguajes y Autómatas II, cuyo objetivo es integrar las partes del compilador mediante la generación de un archivo ensamblador x86-64. Necesito implementar una función que escriba una función completa en un buffer de memoria.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, lenguaje C y arquitectura x86-64.

Especificación: necesito implementar exactamente la siguiente función, respetando la firma declarada en api_sesion37.h: int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

La función debe generar un ensamblador que contenga, en este orden:

- text
- globl seguido del nombre de la función.
- La etiqueta con el nombre de la función.
- pushq %rbp
- movq %rsp, %rbp
- movq $retorno, %rax
- leave
- ret

Cada instrucción debe escribirse en una línea independiente y terminar con un salto de línea.

También debe cumplir las siguientes condiciones:

- Si nombre o salida son NULL, debe devolver -1.
- Si la capacidad del buffer es insuficiente, debe devolver -1.
- Cuando falte espacio, no debe modificar el contenido del buffer.
- Si la operación se realiza correctamente, debe devolver 0.
- Debe reservar espacio para el terminador nulo de la cadena.
- No debe incluir main().
- Debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror.

Output: entrégame el código completo en C, organizado mediante funciones auxiliares cuando sea conveniente, respetando la firma original. Explica brevemente cómo funciona y cuál es su complejidad temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion37_c.c
/* ia_sesion37_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion37.h. No puede traer main().
 */
#include "api_sesion37.h"
#include <stdio.h>
#include <stddef.h>

static int medir_ensamblador(const char *nombre, int retorno) {
    return snprintf(NULL, 0,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n",
        nombre, nombre, retorno);
}

static int escribir_ensamblador(
    const char *nombre,
    int retorno,
    char *salida,
    size_t capacidad
) {
    return snprintf(salida, capacidad,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n",
        nombre, nombre, retorno);
}

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    int necesarios;
    int escritos;

    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    necesarios = medir_ensamblador(nombre, retorno);

    if (necesarios < 0 || necesarios >= cap) {
        return -1;
    }

    escritos = escribir_ensamblador(
        nombre, retorno, salida, (size_t)cap
    );

    if (escritos < 0 || escritos != necesarios) {
        return -1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

                  === AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
      Caso                             esperado:          obtenido:          resultado
      [ 1] emitir_funcion("main", 7)   esperado: 0        obtenido: 0            OK
      [ 2] salida .globl main          esperado: 1        obtenido: 1            OK
      [ 3] salida pushq %rbp           esperado: 1        obtenido: 1            OK
      [ 4] salida movq $7, %rax        esperado: 1        obtenido: 1            OK
      [ 5] emitir_funcion(NULL)        esperado: -1       obtenido: -1           OK
      [ 6] buffer de 16 bytes          esperado: -1       obtenido: -1           OK

      RESULTADO: 6/6 pruebas superadas
      TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Identifiqué que las pruebas del Test Harness no contemplaban todos los posibles casos límite, como un puntero `salida` nulo, una capacidad igual a cero o negativa, un nombre de función vacío y nombres muy largos. Para atender estos posibles problemas, revisé las validaciones de la implementación y confirmé que se comprueban los punteros y la capacidad antes de escribir. También se utiliza `snprintf()` para calcular el espacio necesario y evitar modificar el buffer cuando no tiene capacidad suficiente. De esta manera, se reduce el riesgo de escribir fuera de los límites de memoria y se garantiza que la función devuelva `-1` cuando los parámetros no son válidos o el espacio resulta insuficiente.

---
**Firma digital:** [Yacqueline12]
