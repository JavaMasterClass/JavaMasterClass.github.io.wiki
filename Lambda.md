### Lambda (Java 8+)
#### Functional Interface
* A lambda function implements a Functional Interface
* A functional interface:
  * have only one abstract method.
  * have as many default, static methods.
  * can have methods from object class.
  * @FunctionalInterface may be used on functional Interface.

#### Function interface examples

```Java
public interface Supplier<T> {
   T get();
}

Supplier<String> supplier = () -> "Hello World!";
```
