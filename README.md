# Aprende Chino

Aplicación web interactiva para aprender y practicar vocabulario chino (mandarín), utilizando caracteres Hanzi, pronunciación Pinyin y significados en español.

El objetivo es facilitar el aprendizaje mediante ejercicios aleatorios que permiten practicar diferentes aspectos del idioma.

---

## Instalación y ejecución

Para utilizar la aplicación es necesario descargar los siguientes archivos:

| Archivo | Descripción |
|---|---|
| `index.html` | Contiene la aplicación y la lógica de los ejercicios. |
| `palabras.js` | Contiene el vocabulario chino utilizado. |

> **Importante:** Los dos archivos deben estar guardados en la misma carpeta para que la aplicación funcione correctamente.

Una vez descargados, basta con abrir `index.html` en un navegador web.

También se puede utilizar una extensión como **Live Server** de Visual Studio Code para ejecutar el proyecto mediante un servidor local.

---

## Características

- **Ejercicios aleatorios:** selección aleatoria de palabras del vocabulario disponible.
- **Configuración personalizada:** permite elegir qué tipos de ejercicios se quieren practicar.
- **Reconocimiento de tonos:** práctica de los cuatro tonos del mandarín.
- **Escritura de caracteres:** práctica interactiva de los trazos de los caracteres chinos.
- **Corrección automática:** comprueba las respuestas y muestra el resultado.
- **Normalización de texto:** las respuestas ignoran las diferencias entre mayúsculas, minúsculas y acentos.
- **Navegación mediante teclado:** permite utilizar la tecla Enter para continuar con los ejercicios.

---

## Tipos de ejercicios

### 1. Elegir el tono correcto

Se muestra el Pinyin de una palabra y hay que seleccionar el tono correspondiente.

Los cuatro tonos disponibles son:

| Tono | Símbolo | Ejemplo |
|:---:|:---:|:---:|
| Primero | ˉ | ā |
| Segundo | ´ | á |
| Tercero | ˇ | ǎ |
| Cuarto | ` | à |

### 2. Escribir el significado

Se muestra un carácter Hanzi o su pronunciación Pinyin y hay que escribir su significado en español.

La corrección permite introducir varias palabras, siendo suficiente con que al menos una coincida con parte del significado esperado.

**Ejemplo:**

Si la respuesta correcta es `amar, amor`, se aceptan respuestas como:

- `amar`
- `amor`

### 3. Escribir el Hanzi

Se muestra el Pinyin de una palabra y hay que reproducir el carácter chino mediante el sistema de escritura interactiva.

Se utiliza Hanzi Writer para practicar el orden y la dirección de los trazos.

### 4. Elegir el Hanzi correcto

Se muestra el Pinyin o el significado de una palabra y aparecen cuatro posibles caracteres chinos.

Hay que seleccionar el carácter correspondiente.

---

## Añadir vocabulario

Para añadir nuevas palabras, hay que modificar el archivo `palabras.js`.

El vocabulario utiliza un objeto JavaScript con la siguiente estructura:

```javascript
const palabrasValidas = {
    "爱": {
        "pinyin": "ài",
        "significado": "amar, amor"
    },
    "你好": {
        "pinyin": "nǐ hǎo",
        "significado": "hola"
    },
    "水": {
        "pinyin": "shuǐ",
        "significado": "agua"
    }
};
```
Cada entrada contiene tres elementos:

| Elemento | Descripción |
|:---|:---|
| Clave | Carácter o conjunto de caracteres Hanzi. |
| `pinyin` | Pronunciación de la palabra mediante el sistema Pinyin. |
| `significado` | Traducción o posibles significados en español. |

Para incorporar nuevas palabras basta con añadir nuevas entradas siguiendo esta estructura.
