# Apuntes de Java – Paradigmas de programación

## Mis apuntes (originales)

### Instalación de la versión de Java

Qué pasaría si en lugar de necesitar un compilador diferente para cada arquitectura de procesador diferente, ya sea Intel, V-Rise, ARM. En lugar de eso, crear máquinas virtuales para cada tipo de arquitectura y que solo necesites un código, y no necesites descargar un nuevo compilador. Esto se le llama portabilidad, y es que el código pueda ser ejecutado por cualquier cosa básicamente. Por eso en un inicio fue considerado un lenguaje para lavadoras de manera despectiva.

El código fuente se manda al compilador, que crea algo que se llama byte codes, lo que lo traduce a operaciones más pequeñas para la máquina. A este tipo de archivo se llama .jar. Es una representación más parecida al lenguaje de la máquina, pero no es ejecutable.

Lo que hace la VM es ejecutar el bytecode. JIT: Just In Time, cuando se ejecuta por primera vez el código, lo que hace es que lo traduce para el sistema operativo en el que estoy (es una de las versiones más modernas), la más moderna lo traduce a algo ejecutable como C++. Java se volvió muy importante para poder concentrarse más en el problema, que en memory leaks y otros problemas del sistema, un ejemplo es el garbage collector. Lo que hace es que cuando sale del lexical scope lo destruye la información.

Java se lanzó en los 90s y cuando salió era muy rudimentario, se volvió más famoso en la Java 1.8 que luego se convirtió en Java 8, se volvió muy icónico, y no ha cambiado mucho desde entonces. Las empresas se quedan más con Java 8. Esta versión es la más popular. Otras versiones populares han sido Java 17 y Java 26. No todos se han migrado a versiones posteriores, por problemas de licencia, ya que se han vuelto más caras las licencias, además de que no todos quieren alterar sus códigos para poder modernizarse.

Existen otras VM diferentes a las de Oracle, a partir de un tema legal que inició Oracle contra Google, por ejemplo OpenJDK, Corretto que es de Amazon, Temurin que es de open source (investigar).

JRE Java Runtime Environment, JDK. Uno para desarrollar, el otro para correr aplicaciones nada más. (Profundizar)

Kotlin es un lenguaje distinto a Java, pero puede cambiarse a bytecode, por lo que lo puede correr en una VM de Java, al igual que Groovy y otros lenguajes también. Kotlin viene poderoso para aplicaciones móviles. *Nota.

Cambiar Java 26 a 25. Se tiene que empezar por un método main. Java es 100% POO, C++ lo tiene implementado. Por lo tanto lo que vamos a ejecutar tiene que ir dentro de una clase que sería `public class Main` y luego `public static` lo que sea `main`. Históricamente, pero en versiones más nuevas, `public` y `static` a lo mejor no es necesario.

Qué significa `static` y `public` en este caso. Algo se hace en `String[] args` que no escuché pero que puede leer el programa, creo que archivos o algo así.

Compilar en Java sin IDE. Me piden la versión 25 para ejecutar este código y no la tengo.

```java
public class Main
{
    public static void main(String[] args)
    {
        System.out.printf("Hola");
    }
}

//Version de java 25

/*void main()
{
    IO.println(String.format("Hello"));
}*/
```

Tengo la que me diste de Temurin pero no sé si sirva.

---

## Correcciones y adiciones

### Portabilidad y arquitecturas
- **"V-Rise" → RISC-V**, una arquitectura de procesador abierta. Las otras son x86 (Intel/AMD) y ARM.
- La idea que describes es el lema de Java: *"Write once, run anywhere"*. Se compila **una vez** a bytecode y cada plataforma tiene su propia JVM que lo ejecuta.
- Sobre las "lavadoras": Java nació en Sun Microsystems como *Oak*, pensado para dispositivos embebidos (electrodomésticos, TV interactiva). La burla tenía algo de origen real.

### Compilación y bytecode
- `javac` genera archivos **`.class`**, que contienen el bytecode. El **`.jar` no es el bytecode**: es un archivo comprimido (tipo zip) que **empaqueta** varios `.class` y recursos.
- El bytecode no lo ejecuta el procesador directamente, lo ejecuta la **JVM**.

### JIT (Just-In-Time)
- El JIT **no traduce a C++**. Traduce el bytecode a **código máquina nativo** del procesador donde corre.
- No lo hace "la primera vez que se ejecuta todo". La JVM empieza **interpretando** el bytecode y compila a código nativo solo los métodos que se ejecutan muchas veces (*hot spots*). Por eso se llama HotSpot.

### Garbage collector
- No destruye al salir del *lexical scope*. Libera objetos cuando **ya no son alcanzables** (ninguna referencia viva apunta a ellos). Cuándo ocurre lo decide la JVM, no el código.
- No elimina del todo los memory leaks: si guardas referencias que ya no usas (por ejemplo en una lista global), el GC no puede liberarlas.

### Versiones y licencias
- Java 1.8 → Java 8. Desde Java 9 se quitó el "1.".
- Versiones **LTS** (soporte largo): 8, 11, 17, 21, **25**. Las demás (como la 26) son versiones intermedias con soporte corto. Por eso piden la 25.
- La licencia de Oracle JDK cambió en 2019 (pago por suscripción en uso comercial). Eso empujó a muchas empresas a alternativas gratuitas.
- Oracle vs. Google fue una disputa porque **Android** usó las APIs de Java.

### Distribuciones del JDK
- **OpenJDK**: la implementación de referencia, de código abierto. La mayoría de las demás parten de ella.
- **Corretto**: distribución de Amazon.
- **Temurin**: distribución de la Eclipse Foundation (proyecto Adoptium), gratuita y muy usada.
- *Pendiente para investigar:* diferencias de soporte y licencia entre ellas.

### JRE vs JDK
- **JRE**: lo necesario para *ejecutar* programas (JVM + librerías estándar).
- **JDK**: todo lo del JRE **más** herramientas de desarrollo (`javac`, `jar`, `javadoc`, depurador...). Para programar necesitas el JDK.
- Hoy el JDK ya incluye lo del JRE, y casi no se distribuye el JRE por separado.

### Otros lenguajes en la JVM
- Kotlin, Groovy y Scala compilan a bytecode y corren en la JVM.
- Kotlin es el lenguaje oficial recomendado para Android.

### "Java es 100% POO"
- Casi. Los **tipos primitivos** (`int`, `double`, `boolean`...) no son objetos. Se acercan a serlo con las clases envoltorio (`Integer`, `Double`...).
- C++ es **multiparadigma**: permite POO, pero no te obliga a ella.

### El método `main`
Pendiente: deducir el porqué de cada palabra.
- `public`: ¿quién necesita poder llamar a `main`?
- `static`: ¿existe ya algún objeto cuando el programa arranca?
- `String[] args`: son los **argumentos de línea de comandos**, no archivos. Son las palabras que escribes después del nombre de la clase al ejecutar, y la JVM las guarda en un arreglo de `String` que le pasa a `main`. Ejemplo: `java Main hola 5` → `args[0]` es `"hola"` y `args[1]` es `"5"`. Siempre llegan como texto, así que `5` hay que convertirlo con `Integer.parseInt(args[1])`. Si no escribes nada, `args` es un arreglo vacío (`args.length == 0`).

```java
public class Main
{
    public static void main(String[] args)
    {
        if (args.length > 0)
            System.out.println("Hola " + args[0]);
        else
            System.out.println("No pasaste argumentos");
    }
}
```

```bash
java Main Jose     # imprime: Hola Jose
java Main          # imprime: No pasaste argumentos
```

  Un archivo que se lee con esos argumentos sería, por ejemplo, `java Main datos.txt`: el programa recibe el **nombre** en `args[0]` y luego él mismo lo abre. Por eso parecía que "leía archivos".
- En versiones nuevas (Java 25) se puede escribir solo `void main()`, sin clase, `public` ni `static`.

### Compilar sin IDE
Con **`javac 21`** (tu caso):

```bash
javac Main.java     # genera Main.class
java Main           # ejecuta
```

- El archivo debe llamarse **`Main.java`** si la clase pública es `Main`.
- La versión clásica (`public class Main`) **sí funciona** en Java 21.
- La versión nueva (`void main()` + `IO.println`) **necesita Java 25**. En Java 21 no compila normal.
- Para usarla, instala **Temurin 25 (JDK)** y verifica con `java -version` y `javac -version`. Con Java 25 puedes correr directo: `java Main.java`.
- Que `javac` diga 21 significa que tu Temurin instalado es la 21 (o que el PATH apunta a otra). Si ya instalaste la 25 y sigue saliendo 21, revisa `JAVA_HOME` y el PATH.

### Lo que el compilador agrega por ti
El compilador no pasa tu código tal cual al bytecode: completa cosas que no escribiste.
- **Constructor por defecto:** si una clase no declara constructor, `javac` agrega uno vacío: `public Main() { super(); }`.
- **`extends Object`:** toda clase que no hereda de otra hereda de `Object`.
- **Imports implícitos:** todo lo de `java.lang` (`String`, `System`, `Integer`...) se importa solo.
- **Sintaxis nueva (Java 25):** si escribes solo `void main() {...}` en `Main.java`, el compilador lo envuelve en una **clase implícita** con el nombre del archivo, algo equivalente a `final class Main { void main() {...} }`. Por eso sí hay clase, solo que no la escribes.

### Ver el código "final" (operación inversa)
Sí se puede ir al revés, de `.class` a algo legible:
- **`javap`**: viene con el JDK y **desensambla** el bytecode. `javap -c Main` muestra las instrucciones, y `javap -p Main` muestra los miembros, incluido el constructor que agregó el compilador.
- **Descompiladores** (CFR, Fernflower, Procyon): reconstruyen código Java aproximado a partir del bytecode. IntelliJ trae Fernflower integrado: abres un `.class` y te lo muestra.
- El resultado **no es idéntico** al original: se pierden comentarios y nombres de variables locales (a menos que compiles con `-g`), y el código puede salir con otra estructura.

```bash
javac Main.java
javap -c Main      # bytecode: ahí aparece public Main() que no escribiste
```

### Estándar: líneas de máximo 80 caracteres
- Regla de estilo: **ninguna línea de código debe pasar de 80 caracteres**. Es una convención, no algo que el compilador exija: el código con más de 80 compila igual.
- Las convenciones de código de Oracle para Java usan 80. Otras guías usan otro límite (la de Google, por ejemplo, usa 100), así que en la materia vale el que pida el profe.
- Si una línea se pasa, se parte en varias, alineando la continuación:

```java
System.out.println("Hola " + args[0]
    + ", bienvenido al curso de paradigmas");
```

- Para revisar si tu archivo tiene líneas largas: `grep -n '.\{81,\}' Main.java` (muestra el número de cada línea de más de 80).

### Argumentos desde la terminal
- Se escriben **después del nombre de la clase** al ejecutar, separados por espacios: `java Main uno dos`.
- Con **Java 25** y el archivo fuente se pueden pasar igual, después del nombre del archivo: `java Main.java uno dos`.
- Si un argumento lleva espacios, va entre comillas: `java Main "Jose Perez"` (entonces `args[0]` es `Jose Perez`).
- Detalle del ejemplo completo en la sección de `String[] args`.

### Nota: usaremos Java 25
- El curso trabaja con **Java 25** (LTS). Esto permite la sintaxis nueva (`void main()` + `IO.println`) y correr directo con `java Main.java`.
- Todo lo que escriba en estos apuntes debe verificarse contra la 25, no contra la 21 que tengo instalada ahora.

### PATH: que el compilador funcione "en automático"
Pendiente investigado. La idea:
- **`PATH`** es una variable de entorno con una lista de carpetas. Cuando escribes `javac` o `java` en la terminal, el sistema busca esos programas **en esas carpetas, en orden**, y usa **el primero que encuentra**.
- Por eso, si `javac -version` dice 21 aunque instalaste la 25, lo más probable es que la carpeta `bin` del JDK 21 aparezca **antes** en el PATH.
- **`JAVA_HOME`** es otra variable: apunta a la carpeta raíz del JDK (sin `\bin`). Muchas herramientas (Maven, Gradle, IDEs) la usan para saber qué JDK usar.

**En Windows:**
1. Instala Temurin 25. En el instalador activa las opciones **"Add to PATH"** y **"Set JAVA_HOME variable"**.
2. Para revisarlo o hacerlo a mano: `Win + R` → `sysdm.cpl` → *Opciones avanzadas* → *Variables de entorno*.
3. Crea o edita `JAVA_HOME` con la ruta del JDK, por ejemplo `C:\Program Files\Eclipse Adoptium\jdk-25...` (la ruta exacta depende de tu instalación).
4. En `Path` agrega `%JAVA_HOME%\bin` y **súbela por encima** de la entrada del JDK 21.
5. **Cierra y abre la terminal** (las ventanas ya abiertas no ven el cambio).
6. Verifica:

```bash
where javac          # lista las rutas encontradas, en orden
javac -version       # debe decir 25
java -version        # debe decir 25
echo %JAVA_HOME%     # en cmd; en PowerShell: $env:JAVA_HOME
```

**En Linux/macOS** (por si acaso), en `~/.bashrc` o `~/.zshrc`:

```bash
export JAVA_HOME=/ruta/al/jdk-25
export PATH="$JAVA_HOME/bin:$PATH"
```

Con esto, `javac` y `java` funcionan desde cualquier carpeta sin escribir la ruta completa.

### Detalle del código
- `System.out.printf("Hola")` no imprime salto de línea. Usa `System.out.println("Hola")` o `printf("Hola%n")`.
