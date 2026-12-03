# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al implementar manualmente el mapeo de TAC, identifiqué que una de las principales dificultades fue interpretar correctamente la sintaxis de los cuádruplos y reconocer los operadores aritméticos. También tuve que considerar que los operandos podían contener números negativos y espacios, por lo que era necesario validar la entrada antes de realizar las operaciones. Otro reto fue evitar errores al convertir los números y controlar los posibles límites de los valores enteros.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando la Sesión 31 de Lenguajes y Autómatas II. En esta actividad estoy aprendiendo cómo se relaciona el código intermedio TAC con las instrucciones que utiliza un procesador x86-64.

Rol: quiero que actúes como un programador especializado en lenguaje C, arquitectura de computadoras y compiladores.

Especificación: necesito implementar las funciones siguientes:
const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

Quiero que cumplan estas condiciones:

- La función mnemonico() debe convertir + en addq, - en subq y * en imulq.
- Si recibe un operador desconocido, debe devolver nop.
- La función ejecutar_tac() debe interpretar cuádruplos con el formato tN = A op B.
- Los operandos serán números decimales con signo.
- Debe realizar correctamente las operaciones de suma, resta y multiplicación.
- Si el cuádruplo está mal formado, debe devolver cero.
- Debe validar la entrada y evitar utilizar datos que no correspondan al formato solicitado.
- Debe respetar exactamente las firmas de api_sesion31.h.
- No debe incluir main(), porque el harness ya contiene esa función.

Output: quiero que me proporciones el código completo en C, con funciones auxiliares y comentarios que expliquen las partes importantes. Necesito que compile con GCC utilizando -std=c11 -Wall -Wextra -Werror.
]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion31_c.c
/* ia_sesion31_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion31.h. No puede traer main().
 */

#include "api_sesion31.h"
#include <stdlib.h>
#include <ctype.h>
#include <errno.h>
#include <string.h>

typedef struct {
    long primero;
    long segundo;
    char operacion;
} Cuadruplo;

static const char *saltar_espacios(const char *texto) {
    while (isspace((unsigned char)*texto)) {
        texto++;
    }
    return texto;
}

static int leer_destino(const char **texto) {
    const char *p = saltar_espacios(*texto);

    if (*p++ != 't' || !isdigit((unsigned char)*p)) {
        return 0;
    }

    while (isdigit((unsigned char)*p)) {
        p++;
    }

    p = saltar_espacios(p);

    if (*p != '=') {
        return 0;
    }

    *texto = p + 1;
    return 1;
}

static int leer_entero(const char **texto, long *valor) {
    char *final;
    const char *inicio = saltar_espacios(*texto);

    errno = 0;
    *valor = strtol(inicio, &final, 10);

    if (inicio == final || errno == ERANGE) {
        return 0;
    }

    *texto = final;
    return 1;
}

static int analizar_cuadruplo(const char *texto, Cuadruplo *q) {
    const char *p;

    if (texto == NULL || q == NULL) {
        return 0;
    }

    p = texto;

    if (!leer_destino(&p) || !leer_entero(&p, &q->primero)) {
        return 0;
    }

    p = saltar_espacios(p);
    q->operacion = *p;

    if (q->operacion != '+' &&
        q->operacion != '-' &&
        q->operacion != '*') {
        return 0;
    }

    p++;

    if (!leer_entero(&p, &q->segundo)) {
        return 0;
    }

    p = saltar_espacios(p);

    return *p == '\0';
}

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default: return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    Cuadruplo q;
    unsigned long bits;
    long resultado;

    if (!analizar_cuadruplo(tac, &q)) {
        return 0;
    }

    switch (q.operacion) {
        case '+':
            bits = (unsigned long)q.primero +
                   (unsigned long)q.segundo;
            break;

        case '-':
            bits = (unsigned long)q.primero -
                   (unsigned long)q.segundo;
            break;

        case '*':
            bits = (unsigned long)q.primero *
                   (unsigned long)q.segundo;
            break;

        default:
            return 0;
    }

    if (sizeof(resultado) != sizeof(bits)) {
        return 0;
    }

    memcpy(&resultado, &bits, sizeof(resultado));
    return resultado;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

              === AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
        Caso                    esperado:                obtenido:           resultado
    [ 1] mnemonico('+')         esperado: addq           obtenido: addq         OK
    [ 2] mnemonico('*')         esperado: imulq          obtenido: imulq        OK
    [ 3] mnemonico('?')         esperado: nop            obtenido: nop          OK
    [ 4] ejecutar_tac("t0 = 4 + 5")   esperado: 9            obtenido: 9            OK
    [ 5] ejecutar_tac("t1 = 10 - 25") esperado: -15          obtenido: -15          OK
    [ 6] ejecutar_tac("t2 = 7 * 6")   esperado: 42           obtenido: 42           OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md


* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código generado por la IA, identifiqué que las pruebas del harness no contemplaban entradas mal formadas, como cuádruplos incompletos, operadores desconocidos o números fuera del rango permitido. Para atender este problema, revisé la función `analizar_cuadruplo()` y comprobé que utiliza funciones auxiliares para validar el destino, los operandos y el operador, además de verificar que no existan caracteres adicionales al final de la instrucción. También revisé el uso de `strtol()` para detectar valores fuera de rango. De esta manera, identifiqué cómo se controlan estos casos aunque no estén incluidos en las seis pruebas proporcionadas.

---
**Firma digital:** [Yacqueline12]
