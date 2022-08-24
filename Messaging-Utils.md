# Stringifier

Ein _Stringifier_ transformiert ein gegebenes Object zu einem String oder _null_, wenn der Stringifier das Objekt nicht zu einem String transformieren kann. Im BasicEnvironment wird standardmäßig ein Stringifier festgelegt, der die folgenden Stringifier in der gegebenen Reihenfolge aufruft und den ersten gelieferten String liefert.

* ReflectionStringifier: Reflection-Klassen (Class, Field, Method und Parameter) werden in eine geeignete Darstellung umgewandelt.

Liefert keiner der Stringifier einen String, wird stattdessen der String von `Objects.toString()` (oder "null") geliefert.

# Context

Ein Objekt von _Context_ enthält Informationen über den Kontext eines Tests. Die Informationen eines Context-Objekts werden bei fehlschlagender Ausführung eines Tests in der Bewertung ausgegeben.

Zum einen ist in einem Context-Objekt das getestete Subjekt festgelegt. Die Angabe kann über ein Stringifier-verträgliches Objekt erfolgen.

Zum anderen sind in einem Context-Objekt _Properties_ festgelegt: Jede Property besteht aus einem _Key_ (String) und einem _Schlüssel_ (beliebiges Stringifier-verträgliches Objekt). Eine Property beschreibt eine Eigenschaft eines konkreten Tests, z.B. die Länge einer Liste, die getestet wurde.

Ein Context kann für beliebig viele Tests verwendet werden. Es wird empfohlen, einen Context je Testklasse oder Testmethode zu erzeugen.

Ein _ContextBuilder_ kann über über die Klassenmethode Assertions2.contextBuilder() abgerufen werden.

