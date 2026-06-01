# Búsqueda Secuencial (Linear Search)

## Concepto

La búsqueda secuencial es el método de búsqueda más simple.

Características principales:

- NO necesita que el vector esté ordenado.
- Recorre elemento por elemento.
- Compara cada posición hasta:
  - encontrar el valor buscado,
  - o llegar al final del vector.
- Si no encuentra el valor:
  - retorna `-1`.

---

# Idea principal

La búsqueda secuencial analiza los elementos uno por uno.

```txt
[14, 3, 51, 7, 92]

Buscar: 7

14 ❌
3 ❌
51 ❌
7 ✅
```

---

# Características

✅ Fácil de implementar  
✅ Funciona con vectores desordenados  
❌ Poco eficiente para estructuras grandes  
❌ Puede recorrer todo el vector  

---

# Búsqueda Secuencial en C++

```cpp
// ----------------------- BUSQUEDA SECUENCIAL -----------------------

struct Alumno
{
    int numero;
    string apellido;
};

int buscarSecuencial(Alumno vec[], int cant, int valor)
{
    for (int i = 0; i < cant; i++)
    {
        // Si encontramos el valor
        if (vec[i].numero == valor)
        {
            cout << "El DNI numero: "
                 << valor
                 << " se encuentra en la posicion: "
                 << i + 1;

            return i;
        }
    }

    // Si no existe
    cout << "El DNI numero: "
         << valor
         << " no existe en la base de datos";

    return -1;
}
```

---

# Explicación paso a paso

## Recorrido del vector

```cpp
for (int i = 0; i < cant; i++)
```

- Recorre todas las posiciones del vector.
- Empieza desde:
  - índice `0`
- Hasta:
  - índice `cant - 1`

---

## Comparación

```cpp
if (vec[i].numero == valor)
```

Compara:

- el valor buscado,
- con el valor actual del vector.

---

## Si encuentra el elemento

```cpp
return i;
```

Devuelve:

- el índice donde fue encontrado.

---

## Si NO encuentra el elemento

```cpp
return -1;
```

Indica que:

- el valor no existe en el vector.

---

# Crear alumno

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

# Función main

```cpp
int main()
{
    int N;
    int M;

    cout << "Ingrese cantidad de alumnos a ingresar: ";
    cin >> N;

    Alumno alumnos[N];

    cargarAlumnos(alumnos, N);

    cout << "Ingrese DNI que desea buscar: ";
    cin >> M;

    buscarSecuencial(alumnos, N, M);
}
```

---

# Búsqueda Secuencial en JavaScript

```javascript
let array = [14, 3, 51, 7, 92, 110, 5, 17, 13, 48];

let elementoBuscado = 33;

function linearSearch(arr, valor) {

  for (let i = 0; i < arr.length; i++) {

    // Si encontramos el valor
    if (arr[i] === valor) {

      console.log(
        `El elemento buscado se encuentra en la posición de indice ${i}`
      );

      return i;
    }
  }

  // Si no existe
  console.log("El elemento buscado no se encuentra en el array!");

  return -1;
}

let indiceEncontrado = linearSearch(array, elementoBuscado);
```

---

# Resultado esperado

## Si el elemento existe

```txt
El elemento buscado se encuentra en la posición de indice 3
```

---

## Si el elemento NO existe

```txt
El elemento buscado no se encuentra en el array!
```

---

# Complejidad temporal

## Mejor caso

```txt
O(1)
```

El elemento está en la primera posición.

---

## Peor caso

```txt
O(n)
```

Porque puede necesitar recorrer todo el vector.

---

# Comparación con búsqueda binaria

| Algoritmo | Requiere ordenamiento | Complejidad |
|---|---|---|
| Búsqueda secuencial | ❌ No | O(n) |
| Búsqueda binaria | ✅ Sí | O(log n) |

---

# Ventajas

✅ Muy simple  
✅ Fácil de entender  
✅ Funciona con datos desordenados  

---

# Desventajas

❌ Lenta en estructuras grandes  
❌ Puede recorrer todos los elementos  

---

# Resumen visual

```txt
Recorrido secuencial:

[14] -> [3] -> [51] -> [7] -> [92]

Se analiza elemento por elemento
hasta encontrar el valor.
```