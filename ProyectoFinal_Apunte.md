# POO en Java: figuras geométricas

## Idea general

```mermaid
classDiagram
    class Calculable {
        <<interface>>
        +calcularArea() double
        +calcularPerimetro() double
    }
    class Figura {
        <<abstract>>
        -nombre: String
        +obtenerInformacion() String
    }
    class Circulo
    class Rectangulo
    class Triangulo
    class GestorFiguras~T extends Figura~
    Calculable <|.. Figura
    Figura <|-- Circulo
    Figura <|-- Rectangulo
    Figura <|-- Triangulo
    GestorFiguras o-- Figura
```

## Conceptos

| Concepto | Qué es | Dónde se ve |
|---|---|---|
| **Interfaz** | Contrato: dice *qué* se debe poder hacer, no *cómo* | `Calculable` |
| **Clase abstracta** | Clase incompleta; no se instancia. Puede tener atributos, código y métodos `abstract` | `Figura` |
| **Herencia** | `extends`: la hija reutiliza lo de la madre y agrega lo suyo | `Circulo extends Figura` |
| **Polimorfismo** | Una referencia de tipo madre apunta a objetos hijos; Java elige el método según el objeto real (en ejecución) | `figura.calcularArea()` |
| **Generics** | Clase parametrizada por tipo; `T extends Figura` limita qué tipos acepta | `GestorFiguras<T extends Figura>` |
| **Encapsulamiento** | Atributos `private` + getters/setters que validan | `radio`, `nombre` |

## Código clave

```java
public interface Calculable {
    double calcularArea();
    double calcularPerimetro();
}

public abstract class Figura implements Calculable {
    private String nombre;
    public Figura(String nombre) { this.nombre = nombre; }
    // calcularArea y calcularPerimetro quedan sin cuerpo: las hijas los implementan
}

public class Circulo extends Figura {
    private double radio;
    public Circulo(double radio) {
        super("Circulo");               // llama al constructor de Figura
        this.radio = radio;
    }
    @Override public double calcularArea() { return Math.PI * radio * radio; }
    @Override public double calcularPerimetro() { return 2 * Math.PI * radio; }
}

public class GestorFiguras<T extends Figura> {
    private final ArrayList<T> figuras = new ArrayList<>();
    public void agregar(T f) { figuras.add(f); }
}
```

```java
GestorFiguras<Figura> gestor = new GestorFiguras<>();
gestor.agregar(new Circulo(5));        // polimorfismo
gestor.agregar(new Triangulo(3, 4, 5));
```

## Fórmulas

- Círculo: $A = \pi r^2$, $P = 2\pi r$
- Rectángulo: $A = b \cdot h$, $P = 2(b + h)$
- Triángulo (Herón): $s = \frac{a+b+c}{2}$, $A = \sqrt{s(s-a)(s-b)(s-c)}$

## Preguntas para repasar

1. ¿Por qué se puede tener una variable `Figura f` si no se puede hacer `new Figura()`?
2. ¿Cuándo decide Java qué `calcularArea()` ejecutar: al compilar o al correr?
3. ¿Qué pasaría con `GestorFiguras<String>`?
4. ¿Qué diferencia hay entre una interfaz y una clase abstracta, y por qué `Figura` implementa `Calculable` sin escribir los métodos?
