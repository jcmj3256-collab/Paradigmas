# Sesión POO 1: Encapsulamiento y abstracción
**17 de diciembre de 2026**

## Conceptos

| Concepto | Qué es | Pregunta que responde | En la clase |
|---|---|---|---|
| **Clase** | El molde: define atributos y métodos | ¿Qué forma tendrá? | `Sesion1POO` |
| **Objeto** | Lo que sale del molde, con sus propios datos | ¿Cuál en concreto? | `Sesion1POO c(500);` |
| **Encapsulamiento** | Ocultar los datos y permitir cambiarlos solo con métodos que respeten las reglas del objeto | ¿Cómo protejo lo de dentro? | `private` + validaciones |
| **Abstracción** | Mostrar **qué** hace un objeto y ocultar **cómo** lo hace | ¿Qué puedo hacer con esto? | `retirar()`, `mostrarSaldo()` |

```
ENCAPSULAMIENTO
 ├── private ........ nadie toca el dato desde fuera
 ├── validaciones ... solo entran cambios con sentido
 └── métodos ........ la única puerta: depositar / retirar
```

## Mi clase

```cpp
#include <stdexcept>

class Sesion1POO
{
private:
    double saldo;

public:
    Sesion1POO(double saldo = 0) : saldo(saldo)
    {
        if (saldo < 0)
        {
            throw std::invalid_argument("saldo no valido");
        }
    }

    void depositar(double deposito)
    {
        if (deposito <= 0)
        {
            throw std::invalid_argument("El deposito tiene que ser positivo.");
        }
        saldo += deposito;
    }

    void retirar(double retiro)
    {
        if (retiro <= 0 || retiro > saldo)
        {
            throw std::invalid_argument("El retiro es invalido.");
        }
        saldo -= retiro;
    }

    double mostrarSaldo()
    {
        return saldo;
    }
};
```

## Lo que aprendí corrigiendo

- `private` no basta: con un `setSaldo` sin validar se puede guardar -5000.
- `setSaldo` sobra: un saldo cambia con **acciones** (depositar, retirar).
- Lo que protege es la **validación** (`if`); la excepción solo avisa del rechazo.
- Un atributo sin inicializar tiene valor basura (leerlo es comportamiento indefinido).
- Un constructor con valor predeterminado (`double saldo = 0`) reemplaza a dos constructores.
- Si el constructor lanza una excepción, el objeto **no llega a existir**.
- Casos límite: retirar todo el saldo sí se vale; abrir con 0 también.
- Un método que solo lee es seguro porque no cambia nada.
- Si cambio la representación interna (pesos a centavos) y convierto dentro de la clase, quien la usa no cambia su código.

## Pendiente para la próxima

- [ ] ¿Qué palabra va después de los paréntesis de un método de solo lectura y qué garantiza?
- [ ] **Herencia:** ¿cómo haría una cuenta de ahorro sin herencia y qué problema habría al corregir un error en `retirar`?
- [ ] Escribir `CuentaAhorro` heredando de `Sesion1POO`, con `aplicarInteres(double tasa)`.
- [ ] ¿Puede `aplicarInteres` hacer `saldo += ...`? Predecir qué dirá el compilador y justificar la decisión de diseño.
