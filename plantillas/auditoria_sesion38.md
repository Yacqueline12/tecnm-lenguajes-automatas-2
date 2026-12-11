# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, una de las dificultades fue comprender cómo conservar únicamente los 8 bits inferiores del valor recibido, especialmente cuando se utilizan números negativos o mayores que 255. También tuve que identificar cómo recorrer una cadena de símbolos y reconocer cuáles terminaban exactamente en :U, sin contar los que terminaban en :T. Para resolverlo, utilicé una máscara de bits en la primera función y un recorrido carácter por carácter en la segunda, identificando el final de cada token y revisando sus dos últimos caracteres.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 38 de Lenguajes y Autómatas II. En esta actividad estoy aprendiendo cómo funciona el enlace de programas en Linux, qué sucede con los símbolos definidos e indefinidos y cómo se obtiene el código de salida de un programa. Necesito implementar dos funciones en C que cumplan con el contrato proporcionado.

Rol: quiero que actúes como un ingeniero de software especializado en lenguaje C, compiladores, enlazadores y arquitectura de sistemas.

Especificación: necesito implementar exactamente las siguientes funciones, respetando las firmas declaradas en api_sesion38.h:


int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

- La función codigo_salida() debe conservar únicamente los 8 bits inferiores del valor recibido, utilizando la operación equivalente a `retorno_main & 0xFF`. Debe funcionar correctamente con valores negativos y positivos mayores que 255.

- La función `simbolos_sin_resolver()` debe recorrer una tabla de símbolos cuyos elementos están separados por espacios. Debe contar únicamente los tokens que terminen exactamente en `:U`, porque representan símbolos indefinidos. Los tokens terminados en `:T` no deben contarse. Si la tabla está vacía, debe devolver 0. También debe evitar errores si recibe un puntero nulo.

Output: quiero que me entregues el código completo en C, respetando las firmas originales, sin incluir `main()` y utilizando únicamente bibliotecas estándar. Puedes organizar la solución con funciones auxiliares para que sea clara y fácil de mantener. Explícame brevemente cómo funciona cada función y cuál es su complejidad temporal y espacial. El código debe compilar con GCC utilizando `-std=c11 -Wall -Wextra -Werror`.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion38_c.c
/* ia_sesion38_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion38.h. No puede traer main().
 */
#include "api_sesion38.h"
#include <ctype.h>
#include <stddef.h>

static int es_simbolo_indefinido(const char *inicio, size_t longitud) {
    if (longitud < 2) {
        return 0;
    }

    return inicio[longitud - 2] == ':' &&
           inicio[longitud - 1] == 'U';
}

int codigo_salida(int retorno_main) {
    return (int)((unsigned int)retorno_main & 0xFFu);
}

int simbolos_sin_resolver(const char *tabla) {
    const char *cursor;
    const char *inicio;
    int cantidad = 0;

    if (tabla == NULL) {
        return 0;
    }

    cursor = tabla;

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

        if (es_simbolo_indefinido(
                inicio, (size_t)(cursor - inicio))) {
            cantidad++;
        }
    }

    return cantidad;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)


            === AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
     Caso                          esperado:              obtenido:        resultado
    [ 1] codigo_salida(42)         esperado: 42           obtenido: 42         OK
    [ 2] codigo_salida(256)        esperado: 0            obtenido: 0          OK
    [ 3] codigo_salida(-1)         esperado: 255          obtenido: 255        OK
    [ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2                    obtenido: 2            OK
    [ 5] simbolos_sin_resolver("")       esperado: 0           obtenido: 0         OK
    [ 6] simbolos_sin_resolver("main:T")   esperado: 0         obtenido: 0         OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Identifiqué que las pruebas del Test Harness no contemplaban todos los casos límite, como recibir un puntero nulo, encontrar varios espacios consecutivos, utilizar tabulaciones o encontrar tokens con caracteres adicionales después de :U. Para atender esta situación, revisé las validaciones y el recorrido de la cadena. Comprobé que el código verifica el puntero antes de recorrerlo, reconoce diferentes espacios en blanco como separadores y solamente cuenta los tokens cuyos dos últimos caracteres son exactamente :U. De esta manera, pude identificar qué situaciones no estaban incluidas en las pruebas principales y verificar cómo las maneja la implementación.

---
**Firma digital:** [Yacqueline12]
