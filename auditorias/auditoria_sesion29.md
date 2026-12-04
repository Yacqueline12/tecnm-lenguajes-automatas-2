# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Jimena Yacqueline Canche Pablo]  
**Matrícula:** [24531347]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar la implementación manual, tuve dificultad para identificar qué instrucciones debían conservarse y cuáles debían eliminarse después de encontrar un GOTO o un RETURN.
- Para resolverlo tuve que controlar el recorrido del arreglo mediante una variable que indicara si las instrucciones todavía eran alcanzables. Cuando encontraba un GOTO o RETURN, conservaba esa instrucción y dejaba de copiar las siguientes hasta encontrar una etiqueta terminada en dos puntos.
- También tuve que cuidar la compactación del arreglo, porque necesitaba colocar las instrucciones válidas en las primeras posiciones sin cambiar su orden original. Otro aspecto importante fue evitar accesos fuera de los límites y manejar correctamente una lista vacía.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto: estoy trabajando con código intermedio TAC y necesito optimizar una lista de instrucciones eliminando aquellas que nunca podrán ejecutarse después de un salto o una instrucción de retorno.

Rol: quiero que actúes como un ingeniero de software especializado en compiladores y optimización de código intermedio.

Especificación: necesito implementar la siguiente función:
int eliminar_muerto(char lineas[][64], int n);

Debe cumplir estas condiciones:
- Debe cumplir estas condiciones:
- Recorrer el arreglo de instrucciones TAC.
- Conservar la instrucción GOTO y eliminar las instrucciones posteriores hasta encontrar una etiqueta.
- Conservar la instrucción RETURN y eliminar las instrucciones posteriores hasta encontrar una etiqueta.
- Reconocer las etiquetas porque terminan en dos puntos.
- Conservar siempre las etiquetas y continuar el recorrido después de encontrarlas.
- Compactar las instrucciones sobrevivientes dentro del mismo arreglo.
- Mantener el orden original de las instrucciones.
- Devolver el nuevo tamaño del arreglo.
- Manejar correctamente una lista vacía o un tamaño menor o igual a cero.
- No agregar una función main(), porque el programa será evaluado mediante un harness externo.

Output: entrégame una solución modular en C, utilizando funciones auxiliares para identificar saltos, retornos y etiquetas. Incluye comentarios breves y explica cómo funciona la implementación. La solución debe compilar con GCC utilizando -std=c11 -Wall -Wextra -Werror.]
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion29_c.c
/* ia_sesion29_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion29.h. No puede traer main().
 */

#include "api_sesion29.h"
#include <string.h>
#include <ctype.h>

static int es_etiqueta(const char *txt)
{
    int len;

    if (txt == NULL)
        return 0;

    len = (int)strlen(txt);

    while (len > 0 &&
           isspace((unsigned char)txt[len - 1]))
    {
        len--;
    }

    return len > 0 && txt[len - 1] == ':';
}

static int es_corte(const char *txt)
{
    if (txt == NULL)
        return 0;

    if (strncmp(txt, "GOTO", 4) == 0)
        return 1;

    if (strncmp(txt, "RETURN", 6) == 0)
        return 1;

    return 0;
}

int eliminar_muerto(char lineas[][64], int n)
{
    int leer;
    int escribir = 0;
    int bloqueado = 0;
    char copia[256][64];

    if (lineas == NULL || n <= 0)
        return 0;

    for (leer = 0; leer < n; leer++)
    {
        strcpy(copia[leer], lineas[leer]);
    }

    for (leer = 0; leer < n; leer++)
    {
        if (bloqueado)
        {
            if (es_etiqueta(copia[leer]))
            {
                strcpy(lineas[escribir++], copia[leer]);
                bloqueado = 0;
            }

            continue;
        }

        strcpy(lineas[escribir++], copia[leer]);

        if (es_corte(copia[leer]))
        {
            bloqueado = 1;
        }
    }

    return escribir;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

            === AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
            Caso                        esperado:          obtenido:         resultado
    [ 1] tras GOTO: nuevo tamano        esperado: 4        obtenido: 4            OK
    [ 2] tras GOTO: etiqueta viva       esperado: L1:      obtenido: L1:          OK
    [ 3] tras RETURN: nuevo tamano      esperado: 4        obtenido: 4            OK
    [ 4] tras RETURN: etiqueta viva     esperado: L5:      obtenido: L5:          OK
    [ 5] sin codigo muerto              esperado: 3        obtenido: 3            OK
    [ 6] lista vacia                    esperado: 0        obtenido: 0            OK

    RESULTADO: 6/6 pruebas superadas
    TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la solución generada por la inteligencia artificial, consideré importante comprobar que las instrucciones GOTO y RETURN se identificaran como palabras completas y no solamente por sus primeras letras.
- También revisé el caso en el que existen varias etiquetas y diferentes bloques de código inalcanzable, porque el programa debe volver a procesar las instrucciones después de cada etiqueta.
- Para evitar errores, utilicé comparaciones de cadenas y comprobaciones de los caracteres posteriores a GOTO y RETURN. Además, revisé que la compactación conservara las instrucciones en su orden original y que las etiquetas no fueran eliminadas.
- Con esta revisión comprendí que la eliminación de código muerto debe realizarse cuidadosamente para no borrar instrucciones que todavía pueden ser necesarias durante la ejecución del programa.

---
**Firma digital:** [Yacqueline12]
