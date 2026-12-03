# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, tuve que identificar primero cómo calcular la cantidad de valores que exceden los registros disponibles. También tuve que prestar atención al recorrido del arreglo de próximos usos, porque debía seleccionar el valor cuyo siguiente uso estuviera más lejano. Una dificultad importante fue controlar los empates, ya que el contrato establece que debe conservarse el índice menor. Además, tuve que contemplar el caso de un arreglo nulo o sin elementos para devolver -1.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando en la Sesión 33 de la materia Lenguajes y Autómatas II. Necesito implementar dos funciones en lenguaje C para resolver el derramamiento a memoria cuando los valores vivos superan la cantidad de registros disponibles.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, administración de registros y programación en C.

Especificación: necesito implementar exactamente estas funciones, respetando las firmas del archivo api_sesion33.h:

int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

- La función ranuras_derrame() debe calcular cuántas ranuras de memoria se necesitan cuando los valores vivos superan los registros disponibles. Si los valores vivos caben en los registros, debe devolver cero.
- La función victima_desalojo() debe recibir un arreglo con los próximos usos de los valores y devolver el índice del valor cuyo próximo uso esté más lejano. 
- Si hay empate, debe seleccionar el índice menor. Si el arreglo es NULL o está vacío, debe devolver -1.
- También necesito que el código contemple correctamente los argumentos inválidos, mantenga las firmas originales y no incluya main(), porque el harness ya contiene esa función.

Output: entrégame el código completo en C, con una estructura modular y funciones auxiliares cuando sean convenientes. Debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror. Incluye una explicación breve de cómo funciona cada función y su complejidad temporal.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion33_c.c
/* ia_sesion33_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion33.h. No puede traer main().
 */

#include "api_sesion33.h"

/* Calcula la cantidad de valores que exceden los registros. */
static int calcular_exceso(int cantidad, int disponibles) {
    if (cantidad <= disponibles) {
        return 0;
    }

    return cantidad - disponibles;
}

/* Busca la posición del próximo uso más lejano. */
static int buscar_uso_lejano(const int *usos, int cantidad) {
    int indice_mayor = 0;
    int indice = 1;

    while (indice < cantidad) {
        if (usos[indice] > usos[indice_mayor]) {
            indice_mayor = indice;
        }

        indice++;
    }

    return indice_mayor;
}

int ranuras_derrame(int vivas, int registros) {
    return calcular_exceso(vivas, registros);
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == 0 || n <= 0) {
        return -1;
    }

    return buscar_uso_lejano(proximos, n);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas


          === AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
       Caso                         esperado:              obtenido:         resultado
    [ 1] ranuras_derrame(12, 8)       esperado: 4          obtenido: 4            OK
    [ 2] ranuras_derrame(10, 8)       esperado: 2          obtenido: 2            OK
    [ 3] ranuras_derrame(3, 8)        esperado: 0          obtenido: 0            OK
    [ 4] victima_desalojo({1,9,4}, 3)       esperado: 1    obtenido: 1            OK
    [ 6] victima_desalojo(NULL, 0)          esperado: -1   obtenido: -1           OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la implementación, observé que el harness contempla algunos casos importantes, pero no prueba todas las condiciones posibles. Por ejemplo, no incluye un arreglo NULL con un tamaño positivo ni un tamaño negativo. Revisé la validación de victima_desalojo() y comprobé que contempla ambos casos devolviendo -1. También revisé que la comparación utilice el operador mayor que, en lugar de mayor o igual, para conservar el índice menor cuando existen empates. De esta manera pude identificar condiciones adicionales que no aparecen directamente en los seis casos del harness.

---
**Firma digital:** [Yacqueline12]
