# Bubble Sort (Método Burbuja)

## Concepto

Bubble Sort compara elementos adyacentes e intercambia sus posiciones cuando están desordenados.

- El menor se mueve hacia la izquierda.
- El mayor termina desplazándose hacia la derecha.
- Es un algoritmo muy repetitivo.
- En cada pasada, solo se acomoda correctamente un elemento (el más grande restante).
- Siempre recorre el arreglo desde el principio hacia el final.

---

# Bubble Sort en C++

```cpp
// Bubble Sort -> compara los elementos adyacentes ubicando el menor a la izquierda

void burbujeo(int vec[], int cant)
{
    int aux;

    for (int i = 0; i < cant - 1; i++)
    {
        for (int j = 0; j < cant - i - 1; j++)
        {
            // Como i crece, se evita llegar hasta el final,
            // porque esa parte ya quedó ordenada

            if (vec[j] > vec[j + 1])
            {
                aux = vec[j];
                vec[j] = vec[j + 1];
                vec[j + 1] = aux;
            }
        }
    }

    // Mostrar vector ordenado
    for (int j = 0; j < cant; j++)
    {
        cout << vec[j] << " ";
    }
}

int main()
{
    int vec[] = {35, 56, 89, 54};

    burbujeo(vec, 4);
}
```

---

# Explicación del algoritmo

## Primer `for`

```cpp
for (int i = 0; i < cant - 1; i++)
```

- Controla la cantidad de pasadas.
- Se repite tantas veces como elementos haya en el vector.
- En cada pasada:
  - el elemento más grande restante queda ubicado al final.

---

## Segundo `for`

```cpp
for (int j = 0; j < cant - i - 1; j++)
```

- Recorre el vector comparando elementos adyacentes.
- Se usa `cant - i - 1` porque:
  - la parte final ya quedó ordenada,
  - entonces no hace falta volver a recorrerla.

---

## Intercambio (swap)

```cpp
if (vec[j] > vec[j + 1])
{
    aux = vec[j];
    vec[j] = vec[j + 1];
    vec[j + 1] = aux;
}
```

Si el elemento izquierdo es mayor que el derecho:

1. Se guarda temporalmente.
2. Se intercambian las posiciones.

---

# Bubble Sort en JavaScript

## Ordenando números o strings

```javascript
// let array = [5, 4, 1, 6, 3, 2];

let array = ["Zapato", "Auto", "Torta"];

// Primer for:
// repite el proceso la cantidad de veces necesaria
for (let j = 0; j < array.length; j++) {

  // Segundo for:
  // recorre comparando elementos adyacentes
  for (let i = 0; i < array.length; i++) {

    if (array[i] > array[i + 1]) {

      let aux = array[i];
      array[i] = array[i + 1];
      array[i + 1] = aux;
    }
  }
}

console.log(array);

// Resultado:
// [ 'Auto', 'Torta', 'Zapato' ]
```

---

# Bubble Sort con objetos

## Ordenar por edad

```javascript
let array2 = [
  {
    nombre: "Lautaro",
    edad: 24,
  },
  {
    nombre: "Mariana",
    edad: 17,
  },
  {
    nombre: "Croma",
    edad: 38,
  },
];

for (let j = 0; j < array2.length; j++) {

  for (let i = 0; i < array2.length - 1; i++) {

    if (array2[i].edad > array2[i + 1].edad) {

      let aux = array2[i];
      array2[i] = array2[i + 1];
      array2[i + 1] = aux;
    }
  }
}

console.log(array2);
```

---

# Resultado esperado

```javascript
[
  {
    nombre: "Mariana",
    edad: 17,
  },
  {
    nombre: "Lautaro",
    edad: 24,
  },
  {
    nombre: "Croma",
    edad: 38,
  },
]
```

---

# Complejidad

## Complejidad temporal

Peor caso:

```txt
O(n²)
```

Porque:

- Hay un `for` dentro de otro `for`.
- Cada elemento puede compararse muchas veces.

---

# Características de Bubble Sort

✅ Fácil de entender  
✅ Fácil de implementar  
❌ Poco eficiente para listas grandes  
❌ Hace muchas comparaciones repetidas  

---

# Idea visual

```txt
[5, 4, 3, 2]

5 > 4 -> swap
[4, 5, 3, 2]

5 > 3 -> swap
[4, 3, 5, 2]

5 > 2 -> swap
[4, 3, 2, 5]
```

Al terminar la primera pasada:

- el `5` ya quedó en su posición final.