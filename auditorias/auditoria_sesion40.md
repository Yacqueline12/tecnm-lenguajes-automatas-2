# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar esta actividad manualmente, tuve dificultad para recorrer correctamente las instrucciones del programa y distinguir entre una asignación y una sentencia `return`. También tuve que considerar cómo guardar los valores de las variables, actualizar una variable cuando recibía otra asignación y recuperar su valor cuando se utilizaba en una expresión. Para resolverlo, utilicé una tabla de variables y los ayudantes proporcionados en la plantilla.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 40 de Lenguajes y Autómatas II. Necesito completar la función ejecutar_programa() para interpretar un pequeño lenguaje de programación que utiliza asignaciones de variables y sentencias return.

Rol: actúa como un programador experto en lenguaje C y compiladores, especializado en interpretación de expresiones y manejo de variables.

Especificación: desarrolla una implementación de ejecutar_programa(const char *fuente) que cumpla con las siguientes condiciones:

- Respeta exactamente la firma declarada en api_sesion40.h.
- Recorre las instrucciones en el orden en que aparecen.
- Reconoce asignaciones de variables y almacena sus valores.
- Permite utilizar variables previamente asignadas.
- Admite los operadores +, - y *, con un solo operador por expresión.
- Las variables no declaradas deben considerarse con valor cero.
- Si encuentra return, devuelve el resultado y termina la ejecución.
- Si el programa está vacío, no contiene return o recibe NULL, devuelve cero.
- No debe incluir una función main().
- Debe compilar con -std=c11 -Wall -Wextra -Werror.

Output: entrega el código completo en C para el archivo ia_sesion40_c.c, con una implementación clara, organizada y diferente en su estructura a la versión del Artesano. Debe respetar el contrato y superar los seis casos de prueba del harness de la Sesión 40.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion40_c.c
/* ia_sesion40_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion40.h. No puede traer main().
 */
#include "api_sesion40.h"
#include <ctype.h>
#include <stdlib.h>
#include <string.h>

#define MAX_TOKENS 512
#define MAX_VARIABLES 64

typedef enum {
    TOKEN_NOMBRE,
    TOKEN_NUMERO,
    TOKEN_MAS,
    TOKEN_MENOS,
    TOKEN_MULTIPLICAR,
    TOKEN_IGUAL,
    TOKEN_PUNTO_COMA,
    TOKEN_RETURN,
    TOKEN_INVALIDO
} TipoToken;

typedef struct {
    TipoToken tipo;
    char texto[32];
    long numero;
} Token;

typedef struct {
    char nombre[32];
    long valor;
} Dato;

static int separar(const char *fuente, Token lista[]) {
    int total = 0;

    while (*fuente != '\0') {
        Token actual;

        if (isspace((unsigned char)*fuente)) {
            fuente++;
            continue;
        }

        if (total >= MAX_TOKENS) {
            return -1;
        }

        actual.numero = 0;
        actual.texto[0] = '\0';

        if (isalpha((unsigned char)*fuente) || *fuente == '_') {
            int longitud = 0;

            while (isalnum((unsigned char)*fuente) || *fuente == '_') {
                if (longitud < 31) {
                    actual.texto[longitud++] = *fuente;
                }
                fuente++;
            }

            actual.texto[longitud] = '\0';

            if (strcmp(actual.texto, "return") == 0) {
                actual.tipo = TOKEN_RETURN;
            } else {
                actual.tipo = TOKEN_NOMBRE;
            }
        } else if (isdigit((unsigned char)*fuente)) {
            char numero[32];
            int longitud = 0;

            while (isdigit((unsigned char)*fuente)) {
                if (longitud < 31) {
                    numero[longitud++] = *fuente;
                }
                fuente++;
            }

            numero[longitud] = '\0';
            actual.numero = strtol(numero, NULL, 10);
            actual.tipo = TOKEN_NUMERO;
        } else {
            switch (*fuente) {
                case '+':
                    actual.tipo = TOKEN_MAS;
                    break;
                case '-':
                    actual.tipo = TOKEN_MENOS;
                    break;
                case '*':
                    actual.tipo = TOKEN_MULTIPLICAR;
                    break;
                case '=':
                    actual.tipo = TOKEN_IGUAL;
                    break;
                case ';':
                    actual.tipo = TOKEN_PUNTO_COMA;
                    break;
                default:
                    actual.tipo = TOKEN_INVALIDO;
                    break;
            }

            fuente++;
        }

        lista[total++] = actual;
    }

    return total;
}

static long valor_variable(Dato tabla[], int usados, const char *nombre) {
    int i;

    for (i = 0; i < usados; i++) {
        if (strcmp(tabla[i].nombre, nombre) == 0) {
            return tabla[i].valor;
        }
    }

    return 0;
}

static long leer_valor(Token lista[], int total, int *indice,
                       Dato tabla[], int usados) {
    int signo = 1;
    long valor = 0;

    if (*indice < total && lista[*indice].tipo == TOKEN_MENOS) {
        signo = -1;
        (*indice)++;
    } else if (*indice < total &&
               lista[*indice].tipo == TOKEN_MAS) {
        (*indice)++;
    }

    if (*indice >= total) {
        return 0;
    }

    if (lista[*indice].tipo == TOKEN_NUMERO) {
        valor = lista[*indice].numero;
    } else if (lista[*indice].tipo == TOKEN_NOMBRE) {
        valor = valor_variable(tabla, usados,
                               lista[*indice].texto);
    }

    (*indice)++;
    return signo * valor;
}

static long resolver_expresion(Token lista[], int total, int *indice,
                               Dato tabla[], int usados) {
    long izquierda;
    long derecha;
    TipoToken operacion;

    izquierda = leer_valor(lista, total, indice, tabla, usados);

    if (*indice >= total) {
        return izquierda;
    }

    operacion = lista[*indice].tipo;

    if (operacion != TOKEN_MAS &&
        operacion != TOKEN_MENOS &&
        operacion != TOKEN_MULTIPLICAR) {
        return izquierda;
    }

    (*indice)++;
    derecha = leer_valor(lista, total, indice, tabla, usados);

    if (operacion == TOKEN_MAS) {
        return izquierda + derecha;
    }

    if (operacion == TOKEN_MENOS) {
        return izquierda - derecha;
    }

    return izquierda * derecha;
}

long ejecutar_programa(const char *fuente) {
    Token tokens[MAX_TOKENS];
    Dato memoria[MAX_VARIABLES];
    int cantidad_tokens;
    int posicion = 0;
    int ocupadas = 0;

    if (fuente == NULL || *fuente == '\0') {
        return 0;
    }

    cantidad_tokens = separar(fuente, tokens);

    if (cantidad_tokens <= 0) {
        return 0;
    }

    while (posicion < cantidad_tokens) {
        Token *actual = &tokens[posicion];

        if (actual->tipo == TOKEN_PUNTO_COMA) {
            posicion++;
            continue;
        }

        if (actual->tipo == TOKEN_RETURN) {
            long respuesta;

            posicion++;
            respuesta = resolver_expresion(
                tokens, cantidad_tokens, &posicion,
                memoria, ocupadas
            );

            return respuesta;
        }

        if (actual->tipo == TOKEN_NOMBRE &&
            posicion + 1 < cantidad_tokens &&
            tokens[posicion + 1].tipo == TOKEN_IGUAL) {
            char identificador[32];
            long nuevo_valor;
            int encontrado = -1;
            int i;

            strcpy(identificador, actual->texto);
            posicion += 2;

            nuevo_valor = resolver_expresion(
                tokens, cantidad_tokens, &posicion,
                memoria, ocupadas
            );

            for (i = 0; i < ocupadas; i++) {
                if (strcmp(memoria[i].nombre, identificador) == 0) {
                    encontrado = i;
                    break;
                }
            }

            if (encontrado >= 0) {
                memoria[encontrado].valor = nuevo_valor;
            } else if (ocupadas < MAX_VARIABLES) {
                strcpy(memoria[ocupadas].nombre, identificador);
                memoria[ocupadas].valor = nuevo_valor;
                ocupadas++;
            }

            continue;
        }

        posicion++;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba


          === AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
      Caso                        esperado:              obtenido:          resultado
    [ 1] x = 5; return x + 3      esperado: 8            obtenido: 8            OK
    [ 2] x = 2; y = x * 3; return y - 1   esperado: 5    obtenido: 5            OK
    [ 3] a = 4; b = a * a; return b       esperado: 16   obtenido: 16           OK
    [ 4] return 7                  esperado: 7           obtenido: 7            OK
    [ 5] x = 0; return x           esperado: 0           obtenido: 0            OK
    [ 6] return z                  esperado: 0           obtenido: 0            OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA omitió incluir pruebas para los casos en los que el programa recibe un puntero NULL o una cadena vacía. Lo solucioné revisando la función ejecutar_programa() y verificando que compruebe estas condiciones antes de procesar el código fuente, devolviendo cero cuando se presentan. También identifiqué la importancia de comprobar que las variables no asignadas tengan valor cero.

---
**Firma digital:** [Yacqueline12]
