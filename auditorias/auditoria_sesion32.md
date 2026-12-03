# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al implementar manualmente las funciones, identifiqué que una de las principales dificultades fue calcular correctamente los desplazamientos negativos de los temporales utilizando la fórmula establecida. También tuve que validar que los nombres comenzaran con la letra t y que estuvieran formados únicamente por números. Otro problema fue controlar los valores demasiado grandes para evitar desbordamientos. En la selección de registros, tuve que respetar el orden indicado y comprobar que los índices fuera del rango permitido devolvieran "ninguno".
---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 32 de Lenguajes y Autómatas II. Necesito implementar un asignador sencillo de temporales y registros para un backend x86-64.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, lenguaje C y arquitectura de procesadores.

Especificación: necesito implementar las siguientes funciones respetando exactamente las firmas del archivo api_sesion32.h: int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

La función slot_temporal() debe cumplir lo siguiente:

- Recibir nombres de temporales con el formato tN, donde N es uno o más dígitos.
- Calcular el desplazamiento utilizando la fórmula -8 * (N + 1).
- Por ejemplo, t0 debe devolver -8 y t7 debe devolver -64.
- Devolver cero cuando el nombre sea inválido.
- Validar que no existan caracteres adicionales ni desbordamientos numéricos.

La función registro_de_trabajo() debe cumplir lo siguiente:

- Índice 0: %rax.
- Índice 1: %rbx.
- Índice 2: %r10.
- Índice 3: %r11.
- Para índices negativos o iguales o mayores que 4, devolver "ninguno".

Output: entrégame el código completo en C, organizado mediante funciones auxiliares y con validaciones claras. No agregues main(), porque el harness ya contiene esa función. El código debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror. Explica brevemente la complejidad temporal de cada función.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion32_c.c
/* ia_sesion32_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion32.h. No puede traer main().
 */

#include "api_sesion32.h"
#include <limits.h>
#include <errno.h>
#include <stdlib.h>
#include <ctype.h>

static int obtener_indice(const char *temporal,
                          unsigned long long *indice) {
    char *final;
    const char *inicio;

    if (temporal == NULL || temporal[0] != 't') {
        return 0;
    }

    inicio = temporal + 1;

    if (!isdigit((unsigned char)*inicio)) {
        return 0;
    }

    errno = 0;
    *indice = strtoull(inicio, &final, 10);

    if (errno == ERANGE || *final != '\0') {
        return 0;
    }

    return 1;
}

int slot_temporal(const char *temporal) {
    unsigned long long indice;
    unsigned long long limite;
    unsigned long long desplazamiento;

    if (!obtener_indice(temporal, &indice)) {
        return 0;
    }

    limite = ((unsigned long long)INT_MAX + 1ULL) / 8ULL - 1ULL;

    if (indice > limite) {
        return 0;
    }

    desplazamiento = 8ULL * (indice + 1ULL);

    if (desplazamiento == (unsigned long long)INT_MAX + 1ULL) {
        return INT_MIN;
    }

    return -(int)desplazamiento;
}

const char *registro_de_trabajo(int indice) {
    static const char *const registros[] = {
        "%rax",
        "%rbx",
        "%r10",
        "%r11"
    };

    if (indice < 0 || indice >= 4) {
        return "ninguno";
    }

    return registros[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX


        === AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
        Caso                     esperado:            obtenido:           resultado
    [ 1] slot_temporal("t0")     esperado: -8         obtenido: -8           OK
    [ 2] slot_temporal("t7")     esperado: -64        obtenido: -64          OK
    [ 3] slot_temporal("x")      esperado: 0          obtenido: 0            OK
    [ 4] registro_de_trabajo(0)  esperado: %rax       obtenido: %rax         OK
    [ 5] registro_de_trabajo(3)  esperado: %r11       obtenido: %r11         OK
    [ 6] registro_de_trabajo(4)  esperado: ninguno    obtenido: ninguno      OK


    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md


* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la implementación, identifiqué que el harness no contempla algunos casos borde, como nombres de temporales mal formados (t3x, t-1), números demasiado grandes o índices negativos al seleccionar registros. Para comprobar que estos casos estuvieran controlados, revisé la función obtener_indice(), que valida los dígitos y detecta desbordamientos mediante strtoull(). También verifiqué que registro_de_trabajo() devuelva "ninguno" cuando el índice es negativo o está fuera del rango permitido. Así pude identificar que la validación del código contempla situaciones que no aparecen en las seis pruebas proporcionadas.

---
**Firma digital:** [Yacqueline12]
