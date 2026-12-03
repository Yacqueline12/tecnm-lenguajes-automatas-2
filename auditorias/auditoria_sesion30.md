# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente el traductor de AST a TAC, identifiqué que una de las principales dificultades fue recorrer correctamente los nodos del árbol y conservar el orden de las operaciones. También tuve que considerar que no todas las expresiones necesitan generar instrucciones, ya que algunas pueden resolverse mediante el plegado de constantes o las identidades algebraicas. Otra dificultad fue controlar la generación de temporales consecutivos y evitar escribir fuera de los límites del arreglo de instrucciones.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 30 de Lenguajes y Autómatas II. Necesito convertir un árbol sintáctico (AST) en instrucciones de código intermedio TAC, aplicando optimizaciones para evitar operaciones innecesarias.

Rol: quiero que actúes como un programador especializado en compiladores, árboles sintácticos y optimización de código intermedio.

Especificación: necesito implementar en lenguaje C la función:
int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap);

Quiero que la función cumpla con lo siguiente:

- Recorrer el árbol sintáctico y generar las instrucciones TAC necesarias.
- Realizar el plegado de constantes cuando los dos operandos sean numéricos.
- Aplicar las identidades x + 0, x * 1 y x * 0, sin generar operaciones innecesarias.
- No plegar las divisiones entre cero; deben conservarse como instrucciones para el backend.
- Asignar temporales consecutivos comenzando por _t0.
- Guardar en resultado el literal o temporal que contiene el valor final.
- Respetar el tamaño máximo del arreglo de instrucciones y la capacidad del resultado.
- Manejar correctamente los nodos nulos y las operaciones que no puedan procesarse.
- Mantener exactamente la firma indicada en el archivo api_sesion30.h.
- No agregar main(), porque el harness ya contiene esa función.

Output: quiero que me entregues el código completo en C, organizado mediante funciones auxiliares y con comentarios breves. También quiero que expliques cómo se realiza la traducción y la optimización. Debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion30_c.c
/* ia_sesion30_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion30.h. No puede traer main().
 */

#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>
#include <string.h>

typedef struct {
    char (*lineas)[64];
    int limite;
    int usadas;
    int siguiente_temporal;
} Generador;

typedef struct {
    int es_constante;
    int numero;
    char nombre[64];
} Expresion;

static int convertir(const char *texto, int *numero) {
    char *fin;
    long n;

    if (texto == NULL || texto[0] == '\0') {
        return 0;
    }

    n = strtol(texto, &fin, 10);

    if (*fin != '\0' || n < INT_MIN || n > INT_MAX) {
        return 0;
    }

    *numero = (int)n;
    return 1;
}

static int evaluar(const Nodo *nodo, int *resultado) {
    int x, y;
    long long total;

    if (nodo == NULL) {
        return 0;
    }

    if (nodo->tipo == 'N') {
        return convertir(nodo->valor, resultado);
    }

    if (nodo->tipo != 'B' ||
        !evaluar(nodo->izq, &x) ||
        !evaluar(nodo->der, &y)) {
        return 0;
    }

    switch (nodo->op) {
        case '+':
            total = (long long)x + y;
            break;
        case '-':
            total = (long long)x - y;
            break;
        case '*':
            total = (long long)x * y;
            break;
        case '/':
            if (y == 0) {
                return 0;
            }
            total = x / y;
            break;
        default:
            return 0;
    }

    if (total < INT_MIN || total > INT_MAX) {
        return 0;
    }

    *resultado = (int)total;
    return 1;
}

static Expresion crear_constante(int numero) {
    Expresion e = {1, numero, ""};

    snprintf(e.nombre, sizeof(e.nombre), "%d", numero);
    return e;
}

static Expresion crear_variable(const char *nombre) {
    Expresion e = {0, 0, ""};

    snprintf(e.nombre, sizeof(e.nombre), "%s", nombre);
    return e;
}

static int guardar_operacion(Generador *g, char operador,
                             const char *izq, const char *der,
                             char destino[64]) {
    int escrito;

    if (g->usadas >= g->limite) {
        return 0;
    }

    snprintf(destino, 64, "_t%d", g->siguiente_temporal);

    escrito = snprintf(g->lineas[g->usadas], 64,
                       "%s = %s %c %s",
                       destino, izq, operador, der);

    if (escrito < 0 || escrito >= 64) {
        return 0;
    }

    g->usadas++;
    g->siguiente_temporal++;

    return 1;
}

static int traducir(const Nodo *nodo, Generador *g,
                    Expresion *salida) {
    int numero, izq_fijo, der_fijo;
    Expresion izquierda, derecha;
    char temporal[64];

    if (nodo == NULL) {
        return 0;
    }

    if (evaluar(nodo, &numero)) {
        *salida = crear_constante(numero);
        return 1;
    }

    if (nodo->tipo == 'V') {
        *salida = crear_variable(nodo->valor);
        return 1;
    }

    if (nodo->tipo != 'B') {
        return 0;
    }

    izq_fijo = evaluar(nodo->izq, &numero);
    if (izq_fijo) {
        izquierda = crear_constante(numero);
    }

    der_fijo = evaluar(nodo->der, &numero);
    if (der_fijo) {
        derecha = crear_constante(numero);
    }

    if (nodo->op == '*' &&
        ((izq_fijo && izquierda.numero == 0) ||
         (der_fijo && derecha.numero == 0))) {
        *salida = crear_constante(0);
        return 1;
    }

    if (nodo->op == '+' && der_fijo && derecha.numero == 0) {
        return traducir(nodo->izq, g, salida);
    }

    if (nodo->op == '+' && izq_fijo && izquierda.numero == 0) {
        return traducir(nodo->der, g, salida);
    }

    if (nodo->op == '*' && der_fijo && derecha.numero == 1) {
        return traducir(nodo->izq, g, salida);
    }

    if (nodo->op == '*' && izq_fijo && izquierda.numero == 1) {
        return traducir(nodo->der, g, salida);
    }

    if (!traducir(nodo->izq, g, &izquierda) ||
        !traducir(nodo->der, g, &derecha)) {
        return 0;
    }

    if (!guardar_operacion(g, nodo->op,
                           izquierda.nombre, derecha.nombre,
                           temporal)) {
        return 0;
    }

    *salida = crear_variable(temporal);
    return 1;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap) {
    Generador generador;
    Expresion final;

    if (raiz == NULL || lineas == NULL || resultado == NULL ||
        max < 0 || cap <= 0) {
        return -1;
    }

    generador.lineas = lineas;
    generador.limite = max;
    generador.usadas = 0;
    generador.siguiente_temporal = 0;

    resultado[0] = '\0';

    if (!traducir(raiz, &generador, &final)) {
        return -1;
    }

    if (snprintf(resultado, (size_t)cap, "%s", final.nombre) >= cap) {
        resultado[0] = '\0';
        return -1;
    }

    return generador.usadas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos



                === AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
          Caso                     esperado:              obtenido:          resultado
      [ 1] x + 2 * 3 (linea)       esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
      [ 2] x + 2 * 3 (resultado)   esperado: _t0          obtenido: _t0          OK
      [ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
     [ 4] todo constante: sin lineas   esperado: 0        obtenido: 0            OK
     [ 5] todo constante: resultado    esperado: 45       obtenido: 45           OK
     [ 6] x + 0 (identidad)            esperado: x        obtenido: x            OK

     RESULTADO: 6/6 pruebas superadas
     TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código generado por la IA, identifiqué que la función evaluar() vuelve a recorrer los subárboles durante el proceso de traducción. Esto puede provocar que algunos nodos se analicen varias veces y que la complejidad aumente hasta (O(n^2)) en árboles desbalanceados. Aunque las seis pruebas del harness fueron superadas, estas no permiten detectar ese problema de rendimiento. Lo identifiqué mediante la revisión del código y determiné que una posible mejora sería almacenar los resultados de las evaluaciones para evitar recorrer repetidamente los mismos nodos.

---
**Firma digital:** [Yacqueline12]
