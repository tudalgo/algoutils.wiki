# Stringifier

Ein _Stringifier_ transformiert ein gegebenes Object zu einem String oder _null_, wenn der Stringifier das Objekt nicht zu einem String transformieren kann. Im BasicEnvironment wird standardmäßig ein Stringifier festgelegt, der die folgenden Stringifier in der gegebenen Reihenfolge aufruft und den ersten gelieferten String liefert.

* ReflectionStringifier: Reflection-Klassen (Class, Field, Method und Parameter) werden in eine geeignete Darstellung umgewandelt.

Liefert keiner der Stringifier einen String, wird stattdessen der String von `Objects.toString()` (oder "null") geliefert.

# Context