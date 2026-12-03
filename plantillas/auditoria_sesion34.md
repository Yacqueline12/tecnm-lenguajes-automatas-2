# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al desarrollar la solución manualmente, identifiqué que el principal problema era calcular correctamente el espacio que debía reservarse en la pila para las variables locales, sin perder la alineación de 16 bytes requerida por la convención ABI System V. También tuve que considerar que cada registro callee-saved guardado modifica la posición del puntero RSP en bloques de 8 bytes. Otro aspecto importante fue evitar que los cálculos produjeran desbordamientos cuando se utilizaran valores grandes. Para resolverlo, utilicé una condición que ajusta el espacio reservado hasta obtener la alineación correcta y validé que los parámetros no fueran negativos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy realizando la Sesión 34 de Lenguajes y Autómatas II. Necesito implementar dos funciones en C relacionadas con el marco de pila de una función en arquitectura x86-64.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores, arquitectura de computadoras y programación en lenguaje C.

Especificación: necesito implementar exactamente las siguientes funciones, respetando las firmas del archivo api_sesion34.h:

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

La función marco_alineado() debe calcular el menor tamaño de espacio que se necesita reservar para las variables locales, manteniendo la alineación de la pila a 16 bytes después de considerar que previamente se guardaron %rbp y los registros callee-saved.

Debe cumplir estas condiciones:
- Cada registro callee-saved ocupa 8 bytes.
- El tamaño calculado debe cubrir todas las variables locales.
- La pila debe quedar alineada a 16 bytes antes de realizar una llamada.
- Si locales o callee_saved son negativos, debe devolver -1.
- Debe evitar desbordamientos al realizar los cálculos.

La función epilogo() debe devolver exactamente la cadena leave; ret, sin espacios ni texto adicional.

Output: entrégame el código completo en C, con funciones auxiliares cuando sean convenientes, sin agregar main(). Debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror. También explica brevemente cómo funciona la solución y cuál es su complejidad temporal.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion34_c.c
/* ia_sesion34_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion34.h. No puede traer main().
 */
#include "api_sesion34.h"
#include <limits.h>

/* Calcula los bytes adicionales para completar la alineación. */
static int calcular_relleno(int locales, int callee_saved) {
    int alineacion_requerida;
    int resto;

    alineacion_requerida = (callee_saved % 2 == 0) ? 0 : 8;
    resto = (locales + alineacion_requerida) % 16;

    return (16 - resto) % 16;
}

int marco_alineado(int locales, int callee_saved) {
    int relleno;

    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    relleno = calcular_relleno(locales, callee_saved);

    if (locales > INT_MAX - relleno) {
        return -1;
    }

    return locales + relleno;
}

const char *epilogo(void) {
    static const char secuencia[] = "leave; ret";
    return secuencia;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

                === AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
          Caso                        esperado:            obtenido:       resultado
    [ 1] marco_alineado(0, 0)         esperado: 0          obtenido: 0         OK
    [ 2] marco_alineado(8, 0)         esperado: 16         obtenido: 16        OK
    [ 3] marco_alineado(24, 0)        esperado: 32         obtenido: 32        OK
    [ 4] marco_alineado(8, 1)         esperado: 8          obtenido: 8         OK
    [ 5] marco_alineado(-1, 0)        esperado: -1         obtenido: -1        OK
    [ 6] epilogo()                    esperado: leave; ret   obtenido: leave; ret   OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la primera versión del código podía presentar un desbordamiento al sumar directamente locales con el ajuste de alineación antes de calcular el módulo 16. Aunque las seis pruebas del Test Harness fueron superadas, ese caso no estaba contemplado en ellas. Para solucionarlo, modifiqué la función auxiliar calcular_relleno() para trabajar primero con el residuo de locales % 16, evitando realizar una suma potencialmente peligrosa. Además, conservé la validación con INT_MAX antes de sumar el relleno al espacio de variables locales. De esta manera, la solución contempla valores grandes y mantiene el cálculo de alineación correcto.

---
**Firma digital:** [Yacqueline12]
