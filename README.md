# 🥞 Stack (Pila) en TypeScript

Implementación genérica de la estructura de datos **Stack** (LIFO) usando una **lista enlazada simple**, escrita en TypeScript.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Data Structures](https://img.shields.io/badge/Estructuras%20de%20datos-Stack-orange)

## ⚙️ API

| Método      | Complejidad | Descripción                                   |
| ----------- | ----------- | --------------------------------------------- |
| `push(v)`   | O(1)        | Apila un valor en el tope                     |
| `pop()`     | O(1)        | Desapila y devuelve el tope (o `null` si vacía) |

## 💡 Ejemplo

```ts
const pila = new Stack<number>();
pila.push(1);
pila.push(2);
pila.pop(); // 2
pila.pop(); // 1
pila.pop(); // null
```

## 🧠 Cómo funciona

Cada elemento es un `StackNode<T>` que apunta al siguiente. `head` siempre es el tope, así que apilar y desapilar no recorre la lista.

---

Hecho por **Miguel Zapata Jiménez** · [@mzapatadevv](https://github.com/mzapatadevv)
