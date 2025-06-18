## 🧠 ¿Por qué usamos `[cart, setCart]` y no solo `setCart(initialCart)`?

En React, cuando usamos:

```js
const [cart, setCart] = useState(initialCart)
```

React nos devuelve **dos cosas**:

1. `cart` → el **valor actual** del carrito
2. `setCart` → la **función para actualizar** ese valor

---

### ❓ ¿Y si solo tuviéramos `setCart`?

Podríamos hacer esto:

```js
setCart(initialCart)
```

✅ Eso establece un valor inicial.  
❌ Pero **no podríamos leer el valor actual** del carrito después.

Por ejemplo:

```js
console.log(cart) // ❌ Error: cart no está definido
```

---

### ✅ ¿Por qué necesitamos los dos?

| Acción que queremos hacer                     | Necesita `cart` | Necesita `setCart` |
|-----------------------------------------------|------------------|---------------------|
| Mostrar cuántos productos hay                 | ✅ Sí           | ❌ No              |
| Calcular el total del carrito (`cartTotal`)   | ✅ Sí           | ❌ No              |
| Saber si el carrito está vacío (`isEmpty`)    | ✅ Sí           | ❌ No              |
| Agregar o quitar productos                    | ❌ No           | ✅ Sí              |
| Vaciar el carrito                             | ❌ No           | ✅ Sí              |
| Aumentar o disminuir cantidades               | ❌ No           | ✅ Sí              |

---

### ⚛️ React es Reactivo

React necesita:

- Saber **cuál es el valor actual** (`cart`)
- Saber **cómo actualizarlo** (`setCart`)
- Poder **renderizar automáticamente** cada vez que el valor cambia

Por eso `useState` devuelve ambos.

---

### ✨ Analogía simple

Imaginá que tenés una caja:

- 🔍 `cart` → te permite ver qué hay adentro
- ✋ `setCart` → te permite cambiar lo que hay adentro

Si solo tuvieras `setCart`, sería como tirar cosas sin ver si ya había algo.

---

### ✅ En resumen

| Elemento   | ¿Qué hace?                                     |
|------------|------------------------------------------------|
| `cart`     | Valor actual del carrito (estado)              |
| `setCart`  | Función para modificar el carrito              |
| Ambos      | React puede mostrar y actualizar el estado     |

---

### 📌 Conclusión

> React te da `[valor, setValor]` porque **necesitás ver y cambiar el estado**.  
> Solo usar `setCart` sería como escribir sin saber lo que estás borrando.
