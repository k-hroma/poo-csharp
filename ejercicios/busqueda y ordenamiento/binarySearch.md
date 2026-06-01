# Búsqueda Binaria (Binary Search)

## Concepto

La búsqueda binaria es un algoritmo de búsqueda rápida.

Características principales:

- Tiene complejidad temporal:

```txt
O(log n)
```

- Funciona bajo el paradigma:
  - **Dividir y conquistar**.
- El vector o arreglo **debe estar ordenado**.
- En cada paso:
  - elimina la mitad de los elementos posibles,
  - reduciendo muchísimo la cantidad de comparaciones.

---

# Idea principal

En lugar de recorrer elemento por elemento:

1. Se analiza el elemento del medio.
2. Si el valor buscado es menor:
   - se descarta toda la mitad derecha.
3. Si el valor buscado es mayor:
   - se descarta toda la mitad izquierda.

---

# Ejemplo visual

Buscar el número `7`

```txt
[1, 2, 3, 4, 5, 6, 7, 8, 9]

Mitad = 5

7 > 5
=> descartamos la mitad izquierda

[6, 7, 8, 9]

Mitad = 7

Encontrado
```

---

# Búsqueda Binaria en C++

```cpp
// ----------------------- BUSQUEDA BINARIA ----------------------

struct Alumno
{
    int numero;
    string apellido;
};

int busquedaBinaria(Alumno vec[], int cant, int valor)
{
    int inicio = 0;
    int fin = cant - 1;

    // Al comenzar evaluamos todo el vector
    while (fin >= inicio)
    {
        // Calculamos el índice del medio
        int mitad = inicio + (fin - inicio) / 2;

        // Si encontramos el valor
        if (vec[mitad].numero == valor)
        {
            return mitad;
        }

        // Si el valor buscado es menor
        // buscamos en la primera mitad
        if (vec[mitad].numero > valor)
        {
            fin = mitad - 1;
        }

        // Si el valor buscado es mayor
        // buscamos en la segunda mitad
        else
        {
            inicio = mitad + 1;
        }
    }

    // Si no se encontró
    cout << "El valor: " << valor << " no existe." << endl;

    return -1;
}
```

---

# Explicación paso a paso

## Variables principales

```cpp
int inicio = 0;
int fin = cant - 1;
```

- `inicio`
  - marca el comienzo del rango de búsqueda.
- `fin`
  - marca el final del rango.

---

## Cálculo de la mitad

```cpp
int mitad = inicio + (fin - inicio) / 2;
```

Obtiene el índice central del rango actual.

---

## Caso: valor encontrado

```cpp
if (vec[mitad].numero == valor)
{
    return mitad;
}
```

Si el elemento del medio es el buscado:

- devolvemos su posición.

---

## Caso: buscar en la izquierda

```cpp
if (vec[mitad].numero > valor)
{
    fin = mitad - 1;
}
```

Si el valor buscado es menor:

- descartamos toda la mitad derecha.

---

## Caso: buscar en la derecha

```cpp
else
{
    inicio = mitad + 1;
}
```

Si el valor buscado es mayor:

- descartamos toda la mitad izquierda.

---

# Función para crear alumnos

```cpp
Alumno crearAlumno()
{
    Alumno alumno;

    cout << "Ingrese nombre: " << endl;
    cin >> alumno.apellido;

    cout << "Ingrese DNI: " << endl;
    cin >> alumno.numero;

    return alumno;
}
```

---

# Cargar alumnos

```cpp
void cargarAlumnos(Alumno alumnos[], int cant)
{
    for (int i = 0; i < cant; i++)
    {
        alumnos[i] = crearAlumno();
    }
}
```

---

# Mostrar resultado

```cpp
void imprimirResultadoBusqueda(int indice)
{
    if (indice == -1)
        cout << "El alumno no fue encontrado.\n";
    else
        cout << "El alumno se encuentra en la posicion de indice: "
             << indice << endl;
}
```

---

# Función main

```cpp
int main()
{
    int N;
    int valor;
    int indiceResultado;

    cout << "Ingrese cantidad de alumnos a ingresar: ";
    cin >> N;

    Alumno alumnos[N];

    cargarAlumnos(alumnos, N);

    cout << "Ingrese valor que desea buscar: ";
    cin >> valor;

    indiceResultado = busquedaBinaria(alumnos, N, valor);

    imprimirResultadoBusqueda(indiceResultado);
}
```

---

# Búsqueda Binaria en JavaScript

```javascript
let array2 = [1, 2, 3, 4, 5, 6, 7, 8, 9];

let numBuscar = 39;

function binarySearch(array, valorBuscado) {
  let indiceDeBusqueda = 0;
  let limiteDeBusqueda = array.length - 1;

  while (indiceDeBusqueda <= limiteDeBusqueda) {
    const INDICEMITAD = Math.round((indiceDeBusqueda + limiteDeBusqueda) / 2);

    const ELEMENTOMEDIO = array[INDICEMITAD];

    // Si encontramos el valor
    if (ELEMENTOMEDIO == valorBuscado) {
      return INDICEMITAD;
    }

    // Buscar en la izquierda
    if (ELEMENTOMEDIO > valorBuscado) {
      limiteDeBusqueda = INDICEMITAD - 1;
    } else {
      // Buscar en la derecha
      indiceDeBusqueda = INDICEMITAD + 1;
    }
  }

  // Si no existe
  return -1;
}

let indiceEncontrado = binarySearch(array2, numBuscar);

console.log(indiceEncontrado);
```

---

# Resultado esperado

## Si el elemento existe

```txt
6
```

(Ejemplo buscando el número 7)

---

## Si el elemento NO existe

```txt
-1
```

(Ejemplo buscando 39)

---

# Complejidad temporal

## Mejor caso

```txt
O(1)
```

El elemento está justo en el medio.

---

## Peor caso

```txt
O(log n)
```

Porque en cada iteración:

- el problema se divide a la mitad.

---

# Comparación con búsqueda secuencial

| Algoritmo           | Complejidad |
| ------------------- | ----------- |
| Búsqueda secuencial | O(n)        |
| Búsqueda binaria    | O(log n)    |

---

# Ventajas

✅ Muy rápida  
✅ Mucho más eficiente que la búsqueda lineal  
✅ Ideal para estructuras ordenadas

---

# Desventajas

❌ El vector debe estar ordenado  
❌ Más difícil de entender que la búsqueda secuencial

---

# Resumen visual

```txt
inicio ---------- mitad ---------- fin

Si valor < mitad:
    mover fin

Si valor > mitad:
    mover inicio
```
