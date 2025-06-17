# ReactFullStack

#Template String
```
console.log(`Total $${total}`)
```
output:
$100


# Check it mutate
https://doesitmutate.xyz/

# Definitions
### parametro: es una variable declarada en la definición de una función para recibir valores cuando se llama.
### argumento
function sumar(parametro1, parametro2){
    ...
}
sumar(argumento1, argumento2)

# .filter VS .map
| Característica                     | `.map()`                                      | `.filter()`                                      |
|-----------------------------------|-----------------------------------------------|--------------------------------------------------|
| **Propósito principal**           | Transformar cada elemento                     | Filtrar elementos que cumplan una condición      |
| **Entrada esperada**              | Todos los elementos del array                 | Todos los elementos del array                    |
| **Valor de retorno por elemento** | Nuevo valor transformado                      | `true` para mantener, `false` para descartar     |
| **Tamaño del array resultante**   | Igual al original                             | Puede ser menor que el original                  |
| **Tipo de resultado**             | Array transformado                            | Subconjunto del array original                   |
| **Uso típico**                    | Modificar estructura/contenido de elementos   | Obtener solo los elementos que cumplen algo      |


# Optional chaining (?) 

```
const x = {
    name: 1,
    age: 20,
    exams: {
        exam1: 10,
        exam2: 9
    }
}
// if exam3 doesn't exits the script continue
console.log(x.exams?.exam3)
console.log('done.')

```

# Nullish coalescing operator (??)
const exam3 = null ?? 1 // output: 1
const exam3 = undefined ?? 1 // output: 1
const exam4 = 10 ?? 1 // output: 10

# Truthy
https://developer.mozilla.org/en-US/docs/Glossary/Truthy


# Export 1
functions.js
```
export function sumar(num1, num2) {
  return num1 + num2;
}
export function restar(num1, num2) {
  return num1 - num2;
}
```

myApp.js
```
import { sumar, restar } from './functions.js';
const x = sumar(2, 3);    // 5
const y = restar(2, 3);   // -1
console.log(x, y); // 5 -1
```

# Export 2 - default
functions.js
```
export function sumar(num1, num2) {
  return num1 + num2;
}
export function restar(num1, num2) {
  return num1 - num2; 
}
export default multiplication (num1, numw)
```

myApp.js
```
import multiplicationNameChanged, {addition, subtration} from './function.js
const total = multiplicationNameChanged(2,3)
console.log(total) // 5

const restar
```

# 01 GuitarLA - shopping cart
start project:

``` npm create vita@latest ```

options:
```
admin1@admin77:/mnt/c/Users/it77/Documents/GitHub/01-GuitarLA$ npm create vite@latest
Need to install the following packages:
create-vite@6.5.0
Ok to proceed? (y) y


> npx
> create-vite

│
◇  Project name:
│  guitarla
│
◇  Select a framework:
│  React
│
◇  Select a variant:
│  JavaScript + SWC
│
◇  Scaffolding project in /mnt/c/Users/it77/Documents/GitHub/01-GuitarLA/guitarla...
│
└  Done. Now run:

  cd guitarla
  npm install
  npm run dev

admin1@admin77:/mnt/c/Users/it77/Documents/GitHub/01-GuitarLA$ cd guitarla
admin1@admin77:/mnt/c/Users/it77/Documents/GitHub/01-GuitarLA/guitarla$ npm install
```
# useCart.js
### 📦 Desestructuración de Objetos en JavaScript

Supongamos que tienes este objeto:

```js
const persona = {
  nombre: 'Ana',
  edad: 30,
  ciudad: 'Madrid'
} 
```
### Forma tradicional:

```js
const nombre = persona.nombre
const edad = persona.edad
```
### Forma con desestructuración:
```js
const { nombre, edad } = persona 
```

### ¿Qué significa manejar el estado?
Leer y actualizar valores que afectan lo que se muestra en la plantilla.
Tú cambias un dato y React actualiza la interfaz.

# useState VS useEffect
useState (Para gestionar el estado interno del componente)
useEffect (Para manejar efectos secundarios)

# setCart
```js
const [cart, setCart] = useState(initialCart) 
```
**initialCart** no gestiona nada es sólo una función de arranque.

es necesarario useState pues si React no esta "escuchando", y alguien hace 
` cart.push(guitarra) `
el UI no se actualizaría.

| Parte         | Qué es                                                                               |
| ------------- | ------------------------------------------------------------------------------------ |
| `cart`        | ✅ **Variable de estado reactiva**. React la observa.                                 |
| `setCart`     | ✅ **Función que cambia el valor de `cart` y dispara render**. La da React.           |
| `useState`    | ✅ **Hook predefinido de React**. Crea y observa el estado.                           |
| `initialCart` | ✅ **Función que devuelve el valor inicial**. Solo se ejecuta una vez (al principio). |

| Parte     | Qué es                                                                               |
| ------------- | ------------------------------------------------------------------------------------ |
| `useSate`        | ✅ es una función, un Hook de React.                                 |
| `const [cart, setCart]`     | ✅ Desectructura el array devuelto, asignando el primer elemento a cart y el segundo a setCart.           |



# useEffect
```js
  useEffect(() => {
        localStorage.setItem('cart', JSON.stringify(cart))
    }, [cart])
```
### ¿Qué hace?
cada vez que el carrito cambie, guarda su contenido en localStorage para que no se pierda si el usuario recarga la página.

useEffect es como decir cuando pase X, haz Y.
` cart ` el primer cart es el nombre de la key que aparece en la columna google chorme > local Storage.

Sin esta linea se perdería el contenido del carrito al actualizar.

`JSON.stringify` convierte objeto o valor a cadena texto JSON

Este `[cart]` array indica que el efecto solo se ejecuta cuando cart cambia. Es decir, escucha sólo cuando [cart] cambie.

### Resumen
`useState` guarda valor.\
`useEffect` reacciona cuando ese valor cambia.\
`cart` es el objeto vigilado.

### Sin Desestructuración
Si no usaras la desestructuración de array, tendrías que acceder a los elementos del array devuelto por `useState` usando sus índices:

```javascript
import { useState } from 'react';

// Supongamos que initialCart es una función o valor
// const initialCart = () => []; o const initialCart = [];

// Sin desestructuración:
const cartStateArray = useState(initialCart); // useState devuelve un array

const cart = cartStateArray[0];           // El primer elemento es el valor actual del estado
const setCart = cartStateArray[1];         // El segundo elemento es la función actualizadora
```

**Explicación:**

1.  **`const cartStateArray = useState(initialCart);`**
    *   Llamas a `useState` con `initialCart`.
    *   `useState` devuelve un array, por ejemplo, podría ser algo como `[ [], function() { /* lógica para actualizar */ } ]` donde `[]` es el valor inicial de `initialCart`.
    *   Este array completo se asigna a la variable `cartStateArray`.

2.  **`const cart = cartStateArray[0];`**
    *   Para obtener el valor actual del estado (que es el primer elemento del array devuelto por `useState`), accedes a `cartStateArray` usando el índice `0`.

3.  **`const setCart = cartStateArray[1];`**
    *   Para obtener la función que te permite actualizar el estado (que es el segundo elemento del array), accedes a `cartStateArray` usando el índice `1`.

**Comparación:**

*   **Sin desestructuración:**
    ```javascript
    const cartStateArray = useState(initialCart);
    const cart = cartStateArray[0];
    const setCart = cartStateArray[1];
    ```

*   **Con desestructuración (la forma común y preferida):**
    ```javascript
    const [cart, setCart] = useState(initialCart);
    ```

Como puedes ver, la desestructuración es mucho más concisa y legible. Te permite nombrar directamente las dos partes importantes que `useState` te proporciona en una sola línea. Aunque la versión sin desestructurar es funcionalmente idéntica, es menos idiomática en el código React moderno.



# function addToCart(item)
si no existe este **item** lo crea
 ```
 setCart([...cart, item])
 ```

 # function removeFromCart(id)
 crea un nuevo array donde excluye el id que ya no quiere.

 ```
const prevCart = [
  { id: 1, name: 'Guitarra A' },
  { id: 2, name: 'Guitarra B' },
  { id: 3, name: 'Guitarra C' }
]

const id = 2 // queremos eliminar la B

const updatedCart = prevCart.filter(guitar => guitar.id !== id)
 ```

 Resultado:
 ```
updatedCart = [
  { id: 1, name: 'Guitarra A' },
  { id: 3, name: 'Guitarra C' }
]
 ```

 # useMemo
## 🧠 ¿Qué hace esta línea?

```js
const isEmpty = useMemo(() => cart.length === 0, [cart])
```

---

### 🧩 ¿Qué es `isEmpty`?

`isEmpty` es una **constante booleana** (`true` o `false`) que indica si el carrito (`cart`) está vacío.

Sirve para mostrar condiciones como:

```jsx
{isEmpty ? 'El carrito está vacío' : 'Hay productos en el carrito'}
```

---

### ⚛️ ¿Qué hace `useMemo`?

`useMemo` es un **hook de React** que:

- Memoriza el resultado de una función.
- Solo vuelve a calcular ese resultado si cambian sus **dependencias**.

Esto mejora el rendimiento porque evita que se recalculen valores cada vez que el componente se renderiza, a menos que sea realmente necesario.

---

### 🔍 ¿Qué hace `() => cart.length === 0`?

Es una **arrow function** que devuelve:

- `true` si `cart.length === 0` (es decir, si no hay productos en el carrito)
- `false` si hay uno o más productos

React ejecuta esta función **solo cuando cambia el carrito**, y guarda su valor en la constante `isEmpty`.

---

### 📌 ¿Qué significa `[cart]`?

Es el **array de dependencias**.

Le dice a React:

> “Volvé a ejecutar la función solo si cambia `cart`.”

Así evitamos cálculos innecesarios.

---

### 🔁 ¿Qué hace todo junto?

Cada vez que cambia el carrito:

1. React evalúa `cart.length === 0`
2. Guarda el resultado (`true` o `false`) en la constante `isEmpty`
3. Si `cart` no cambia, no se recalcula nada: se reutiliza el valor anterior

---

### 🧠 ¿Por qué no usar directamente `cart.length === 0`?

Podrías escribir esto directamente:

```js
const isEmpty = cart.length === 0
```

Y funcionaría.

Pero `useMemo` se usa como **mejora de rendimiento**, especialmente útil cuando:

- El cálculo es más complejo (en este caso no lo es, pero es una buena práctica).
- Se quiere evitar que el componente se recalculen valores innecesariamente.

---

### ✅ Resumen general

| Elemento                      | Qué hace                                                                 |
|-------------------------------|--------------------------------------------------------------------------|
| `useMemo(...)`                | Memoriza el valor calculado                                              |
| `() => cart.length === 0`     | Devuelve `true` si el carrito está vacío                                |
| `[cart]`                      | Solo vuelve a calcular si cambia `cart`                                 |
| `isEmpty`                     | Valor final que se puede usar para mostrar u ocultar elementos en pantalla |

---

### ✨ Traducción a lenguaje natural

> “React, quiero saber si el carrito está vacío.  
> Calculalo solo cuando `cart` cambie, y guardá ese resultado en `isEmpty`.”

## 🧠 Explicación detallada de:

```js
const cartTotal = useMemo(() => cart.reduce((total, item) => total + (item.quantity * item.price), 0), [cart])
```

---

### 🧩 ¿Qué es `cartTotal`?

`cartTotal` es una constante que representa el **total a pagar** del carrito, sumando el precio de cada producto multiplicado por su cantidad.

---

### ⚛️ ¿Qué hace `useMemo`?

`useMemo` memoriza el resultado del cálculo para no hacerlo cada vez que el componente se renderiza.  
Solo recalcula el total si cambia `cart`.

---

### 🔍 ¿Qué hace `.reduce(...)`?

```js
cart.reduce((total, item) => total + (item.quantity * item.price), 0)
```

- `total` es el acumulador (inicia en `0`)
- `item` es cada producto del carrito
- `item.quantity * item.price` es el subtotal del producto
- El resultado es la suma de todos los subtotales

---

### 📌 ¿Qué hace `[cart]`?

Es el array de dependencias.  
Le dice a React:  
> “Recalculá esto solo si cambia el carrito (`cart`)”.

---

### 🧪 Ejemplo real

```js
cart = [
  { price: 500, quantity: 2 },  // total: 1000
  { price: 300, quantity: 1 }   // total: 300
]
```

Resultado:

```js
cartTotal = 1000 + 300 = 1300
```

---

### ✅ Resumen

| Elemento                              | Qué hace                                                       |
|---------------------------------------|----------------------------------------------------------------|
| `useMemo(...)`                        | Memoriza el valor calculado                                    |
| `cart.reduce(...)`                    | Suma el total del carrito (precio × cantidad por producto)     |
| `(total, item) => total + (...)`      | Función acumuladora del total                                  |
| `0`                                   | Valor inicial del acumulador (`total`)                         |
| `[cart]`                              | Dependencia: solo recalcula si cambia `cart`                   |

---

### ✨ Traducción a lenguaje natural

> “React, por favor calculá el total del carrito  
> sumando el precio por la cantidad de cada producto.  
> Pero solo hacelo si `cart` cambia.”
