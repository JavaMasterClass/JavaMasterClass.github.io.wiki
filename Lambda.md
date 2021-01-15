### Lambda (Java 8+)
 Functional Interface
* A lambda function implements a Functional Interface
* A functional interface:
  * have only one abstract method.
  * have as many default, static methods.
  * can have methods from object class.
  * @FunctionalInterface may be used on functional Interface.

#### Function interface examples
Define functional interface
```Java
@FunctionalInterface
public interface Supplier<T> {
   T get();
}
```
Implement
```Java
Supplier<String> supplier = () -> "Hello World!";
```
Call
```Java
System.out.printf("%s %s", "Output", supplier.get());
```

### Lambda Performance
* Avoid Auto-boxing, Auto-unboxing

