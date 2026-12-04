# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, identifiqué que uno de los principales retos fue distinguir correctamente los saltos condicionales con signo y sin signo, ya que utilizan instrucciones diferentes aunque representen el mismo operador relacional. También tuve que cuidar la sintaxis de cada operador, como <, <=, == y !=, para evitar confusiones al compararlos. Otro detalle importante fue validar los operadores nulos o desconocidos antes de realizar las comparaciones, evitando errores al utilizar strcmp().

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando la Sesión 36 de Lenguajes y Autómatas II. Necesito implementar dos funciones en C para traducir operadores relacionales a instrucciones de salto condicional de ensamblador x86-64 y evaluar comparaciones.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, arquitectura de computadoras y programación en lenguaje C.

Especificación: necesito implementar exactamente las siguientes funciones, respetando las firmas del archivo api_sesion36.h:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

La función salto_para() debe traducir los operadores de la siguiente manera:
- Menor que (<): jl con signo y jb sin signo.
- Menor o igual (<=): jle con signo y jbe sin signo.
- Mayor que (>): jg con signo y ja sin signo.
- Mayor o igual (>=): jge con signo y jae sin signo.
- Igualdad (==): je en ambos casos.
- Diferente (!=): jne en ambos casos.
- Si el operador es desconocido o nulo, debe devolver "nop".

La función evaluar_salto() debe comparar dos valores long y devolver 1 cuando la condición sea verdadera y 0 cuando sea falsa.
- Debe reconocer los operadores <, <=, >, >=, == y !=.
- Si el operador es desconocido o nulo, debe devolver 0.
- Debe evitar operaciones innecesarias y respetar las comparaciones de números con signo.

Output: entrégame el código completo en C, sin agregar main(), respetando las firmas originales. Puedes utilizar funciones auxiliares y estructuras para organizar la solución. El código debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror. Explica brevemente el funcionamiento y la complejidad temporal de cada función.
```]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion36_c.c
/* ia_sesion36_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion36.h. No puede traer main().
 */
#include "api_sesion36.h"
#include <stddef.h>
#include <string.h>

typedef struct {
    const char *operador;
    const char *salto_signado;
    const char *salto_no_signado;
} ReglaSalto;

static const ReglaSalto reglas[] = {
    {"<",  "jl",  "jb"},
    {"<=", "jle", "jbe"},
    {">",  "jg",  "ja"},
    {">=", "jge", "jae"},
    {"==", "je",  "je"},
    {"!=", "jne", "jne"}
};

static const ReglaSalto *buscar_regla(const char *operador) {
    size_t cantidad = sizeof(reglas) / sizeof(reglas[0]);

    if (operador == NULL) {
        return NULL;
    }

    for (size_t i = 0; i < cantidad; i++) {
        if (strcmp(operador, reglas[i].operador) == 0) {
            return &reglas[i];
        }
    }

    return NULL;
}

const char *salto_para(const char *operador, int con_signo) {
    const ReglaSalto *regla = buscar_regla(operador);

    if (regla == NULL) {
        return "nop";
    }

    if (con_signo) {
        return regla->salto_signado;
    }

    return regla->salto_no_signado;
}

static int evaluar_relacion(const char *operador, long a, long b) {
    if (strcmp(operador, "<") == 0) {
        return a < b;
    }

    if (strcmp(operador, "<=") == 0) {
        return a <= b;
    }

    if (strcmp(operador, ">") == 0) {
        return a > b;
    }

    if (strcmp(operador, ">=") == 0) {
        return a >= b;
    }

    if (strcmp(operador, "==") == 0) {
        return a == b;
    }

    if (strcmp(operador, "!=") == 0) {
        return a != b;
    }

    return 0;
}

int evaluar_salto(const char *operador, long a, long b) {
    if (buscar_regla(operador) == NULL) {
        return 0;
    }

    return evaluar_relacion(operador, a, b);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

        === AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
    Caso                            esperado:              obtenido:        resultado
    [ 1] salto_para("<", 1)         esperado: jl           obtenido: jl         OK
    [ 2] salto_para("<", 0)         esperado: jb           obtenido: jb         OK
    [ 3] salto_para("==", 0)        esperado: je           obtenido: je         OK
    [ 4] evaluar_salto("<", 3, 5)   esperado: 1            obtenido: 1          OK
    [ 5] evaluar_salto(">=", 5, 5)  esperado: 1            obtenido: 1          OK
    [ 6] evaluar_salto("!=", 7, 7)  esperado: 0            obtenido: 0          OK
    [ 6] evaluar_salto("!=", 7, 7)  esperado: 0            obtenido: 0          OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Identifiqué que las pruebas del Test Harness no contemplaban algunos casos límite, como recibir un puntero nulo, un operador desconocido o probar todas las combinaciones de operadores con signo y sin signo. Para atender estas situaciones, revisé las validaciones del código y comprobé que buscar_regla() verifica si el operador es nulo antes de utilizar strcmp(). También confirmé que los operadores no reconocidos devuelven "nop" en salto_para() y 0 en evaluar_salto(). De esta manera, se evitan comparaciones inválidas y se proporciona una respuesta definida ante entradas no reconocidas.

---
**Firma digital:** [Yacqueline12]
