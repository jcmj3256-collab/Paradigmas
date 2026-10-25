# Punteros básicos en C++

> Apunte armado con lo que fui deduciendo (técnica Feynman) y corregido paso a paso.
> Estado: direcciones, `*`, `&`, referencias y `nullptr` listos. `->`, `new`/`delete` y polimorfismo con punteros, pendientes.

```
[x] Puntero = variable que guarda una dirección
[x] & y * (qué significan según dónde aparecen)
[x] Puntero contra referencia
[x] nullptr y por qué es peligroso
[~] -> (acceso a miembros con puntero)
[ ] new / delete
[x] Vehiculo* p = &camion  (polimorfismo con punteros)
```

---

## 1. Qué es un puntero

Un puntero es una variable que **guarda una dirección de memoria**. Idea de las casas:

```
a:  [ 5 ]        <- la casa, en la dirección 0x10
p:  [ 0x10 ]     <- un papel con la dirección escrita

p   -> lee el papel                    (0x10)
*p  -> ve a esa dirección y entra      (el 5, es decir, a)
&a  -> la dirección de la casa a       (0x10)
```

```cpp
int a = 5;
int* p = &a;     // p guarda la dirección de a

std::cout << &a;   // 0x10 (por ejemplo)
std::cout << p;    // 0x10  <- lo mismo que &a
std::cout << *p;   // 5     <- lo que hay en esa dirección
```

Lo que comprobé corriéndolo: `&a` y `p` imprimen lo mismo, porque `p` guarda justo la dirección de `a`.

## 2. El mismo símbolo, distintos significados

| Dónde aparece | Símbolo | Significa |
|---|---|---|
| `int* p` (declaración) | `*` | "p es un puntero a int" |
| `*p` (expresión) | `*` | "lo que hay en la dirección que guarda p" |
| `&a` (expresión) | `&` | "la dirección de a" |
| `int& r = a` (declaración) | `&` | "r es otro nombre para a" |

Nota: `int* p` solo dice que `p` es un puntero. Lo que le da la dirección de `a` es el `= &a`.

## 3. Modificar a través del puntero

```cpp
int a = 5;
int* p = &a;
*p = 9;                // ve a la dirección de a y cambia lo que hay
std::cout << a;        // 9
```

## 4. Puntero contra referencia

```cpp
int a = 5;
int& r = a;     // referencia
int* p = &a;    // puntero

r = 9;          // sin símbolos extra: r ES a
*p = 9;         // hay que "ir" con el *
```

| | Referencia (`int& r`) | Puntero (`int* p`) |
|---|---|---|
| Qué es | Otro nombre de la misma variable (los dos nombres existen a la vez) | Una variable que guarda una dirección |
| ¿Se puede cambiar a qué apunta? | No: nace atada a una variable | Sí: `p = &otra;` |
| ¿Puede estar vacía? | No | Sí: `nullptr` |
| Para usar el valor | Se escribe el nombre | Se escribe `*p` |

## 5. `nullptr`: el papel en blanco

Un puntero con `nullptr` no apunta a ninguna casa. Si lo usas con `*`, el programa intenta escribir donde no hay nada:

```cpp
int* q = nullptr;
*q = 1;      // comportamiento indefinido: normalmente el programa se cae
```

No es que el valor "se pierda": el programa **revienta** (en CLion, *Segmentation fault*). Forma segura:

```cpp
if (q != nullptr) {
    *q = 1;
}
```

## 6. Punteros a objetos y `->` (a medias)

```cpp
struct Punto { int x; int y; };

Punto pt = {3, 4};
Punto* p = &pt;

std::cout << (*p).x;   // 3: va al objeto y toma x
std::cout << p->x;     // 3: es lo MISMO, escrito más corto
```

- `p->x` es un atajo para `(*p).x`.
- **Error que tuve:** pensé que la flecha "asigna un valor" o da la dirección de `x`. No: sirve para **acceder a un miembro** a través de un puntero (y con ese acceso se puede leer o asignar: `p->x = 10;`).
- Los paréntesis en `(*p).x` hacen falta porque `.` se evalúa antes que `*`.

## 7. Polimorfismo con punteros

```cpp
Vehiculo* p = &camion;
p->costoViaje(100);
```

`p` guarda la dirección del camión **completo** (no copia nada, no hay slicing); solo lo "mira" como un `Vehiculo`.

```
SIN virtual -> manda el TIPO DEL PUNTERO (Vehiculo)  -> corre la de Vehiculo
CON virtual -> manda el OBJETO REAL (Camion)         -> corre la de Camion
```

| | Sin `virtual` | Con `virtual` |
|---|---|---|
| `p->costoViaje(100)` | `Vehiculo::costoViaje` | `Camion::costoViaje` |
| `delete p` | solo `~Vehiculo()` (la parte de Camion no se destruye: comportamiento indefinido) | `~Camion()` y luego `~Vehiculo()` |

- `= 0` (virtual puro) **no** significa "devuelve 0": significa que la función no tiene cuerpo en la base y toda hija debe escribir el suyo.
- `override` le pide al compilador que verifique que de verdad sobrescribes un método virtual (por eso da error si quitas el `virtual` de la base).
- Orden de destrucción: al revés que la construcción (como desarmar una torre). Se construye `Vehiculo()` -> `Camion()`; se destruye `~Camion()` -> `~Vehiculo()`.

**Con mis palabras:** sin `virtual`, al usar un puntero a la base manda el tipo del puntero (la base). Con `virtual`, manda el objeto real (la hija), y por eso el destructor virtual sirve para destruir las dos partes: la de la hija y la de la base.

## 8. Siguientes escalones

- [ ] Terminar `->` (practicarlo con un struct y con `Vehiculo* p`).
- [ ] `new` y `delete`: objetos en el heap y por qué hay que liberarlos.
- [ ] Fugas de memoria y cómo RAII (y luego `unique_ptr`) las evita.

## Para comprobar que lo entendí (sin ver la solución)

1. Con `int a = 5; int* p = &a; *p = 9;`, ¿qué vale `a` y por qué?
2. ¿Qué imprime `p == &a` y qué compara?
3. ¿Qué diferencia hay entre `p` y `*p`?
4. ¿Qué pasa con `int* q = nullptr; *q = 1;`? ¿Cómo lo evito?
5. ¿Por qué `p->x` y `(*p).x` son lo mismo?
