# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, identifiqué que la principal dificultad era llevar un control independiente de los argumentos enteros y flotantes, porque cada tipo utiliza un banco de registros diferente. Para los argumentos enteros tenía que respetar el orden de los seis registros disponibles, mientras que los flotantes utilizan ocho registros XMM. También debía comprobar que el índice no excediera la capacidad de cada banco para evitar acceder a posiciones fuera de los arreglos. Otro problema fue calcular correctamente cuántos argumentos terminan en la pila, separando primero los enteros de los flotantes y contando los que exceden sus respectivos registros.
---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando la Sesión 35 de Lenguajes y Autómatas II. Necesito implementar dos funciones en C para asignar argumentos a los registros establecidos por la convención ABI System V AMD64 y calcular cuántos argumentos deben enviarse a la pila.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, arquitectura de computadoras y programación en lenguaje C.

Especificación: necesito implementar exactamente las siguientes funciones, respetando las firmas del archivo api_sesion35.h:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

La función registro_argumento() debe asignar los argumentos a los registros correspondientes:
- Los argumentos enteros y punteros utilizan, en orden, %rdi, %rsi, %rdx, %rcx, %r8 y %r9.
- Los argumentos flotantes utilizan, en orden, %xmm0 hasta %xmm7.
- Los contadores de argumentos enteros y flotantes son independientes.
- Si el índice excede la cantidad de registros disponibles, debe devolver "pila".
- Si el índice es negativo o el tipo no es reconocido, debe devolver "pila".

La función en_pila() debe calcular cuántos argumentos exceden la capacidad de sus respectivos bancos de registros:

- Hay seis registros disponibles para argumentos enteros.
- Hay ocho registros disponibles para argumentos flotantes.
- El número de enteros se obtiene restando los flotantes al total.
- Debe sumar los enteros y flotantes que excedan sus respectivas capacidades.
- Si los parámetros son inválidos, debe devolver -1.

Output: entrégame el código completo en C, con funciones auxiliares cuando sean convenientes, sin agregar main(). Debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror. Explica brevemente el funcionamiento y la complejidad temporal de cada función.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion35_c.c
/* ia_sesion35_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion35.h. No puede traer main().
 */

#include "api_sesion35.h"

static const char *const registros_enteros[] = {
    "%rdi", "%rsi", "%rdx",
    "%rcx", "%r8", "%r9"
};

static const char *const registros_flotantes[] = {
    "%xmm0", "%xmm1", "%xmm2", "%xmm3",
    "%xmm4", "%xmm5", "%xmm6", "%xmm7"
};

static int contar_excedentes(int cantidad, int capacidad) {
    if (cantidad > capacidad) {
        return cantidad - capacidad;
    }

    return 0;
}

const char *registro_argumento(int indice, char tipo) {
    if (indice < 0) {
        return "pila";
    }

    if (tipo == 'e') {
        if (indice >= 6) {
            return "pila";
        }

        return registros_enteros[indice];
    }

    if (tipo == 'f') {
        if (indice >= 8) {
            return "pila";
        }

        return registros_flotantes[indice];
    }

    return "pila";
}

int en_pila(int total, int flotantes) {
    int enteros;
    int desbordamiento_enteros;
    int desbordamiento_flotantes;

    if (total < 0 || flotantes < 0 || flotantes > total) {
        return -1;
    }

    enteros = total - flotantes;

    desbordamiento_enteros = contar_excedentes(enteros, 6);
    desbordamiento_flotantes = contar_excedentes(flotantes, 8);

    return desbordamiento_enteros + desbordamiento_flotantes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

            === AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
            Caso                          esperado:            obtenido:     resultado
      [ 1] registro_argumento(0, 'e')     esperado: %rdi       obtenido: %rdi     OK
      [ 2] registro_argumento(5, 'e')     esperado: %r9        obtenido: %r9      OK
      [ 3] registro_argumento(3, 'f')     esperado: %xmm3      obtenido: %xmm3    OK
      [ 4] registro_argumento(6, 'e')     esperado: pila       obtenido: pila     OK
      [ 5] en_pila(8, 0)                  esperado: 2          obtenido: 2        OK
      [ 6] en_pila(7, 3)                  esperado: 0          obtenido: 0        OK

      RESULTADO: 6/6 pruebas superadas
      TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md

* [ ] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la auditoría identifiqué que el Test Harness no comprueba todos los casos límite de la asignación de registros. Por ejemplo, no verifica el último registro flotante disponible (%xmm7), el primer argumento flotante que debe enviarse a la pila (%xmm8), ni los casos de índices negativos o tipos desconocidos. Tampoco prueba parámetros inválidos en la función en_pila(). Aunque la implementación contempla estas situaciones mediante validaciones, consideré importante identificarlas y proponer pruebas adicionales para comprobarlas. La solución utiliza verificaciones de límites antes de acceder a los arreglos y valida que los parámetros de en_pila() sean correctos. Así se evita acceder a posiciones fuera de los límites y se obtiene un cálculo correcto de los argumentos enviados a la pila.
---
**Firma digital:** [Yacqueline12]
