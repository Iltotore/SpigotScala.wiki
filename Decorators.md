SpigotScala provides `implicit` decorators for Spigot. It means you don't need to instantiate the decorator explicitly.

# Example
Let's use the `StringDecorator` with the `color` method:
```scala
import io.github.iltotore.scala.spigot.Implicits._

val translatedText = "&b&lAqua bold".color() //Compilated code: val translatedText = new StringDecorator("&b&lAqua bold").color('&')
```

# List of implicit decorators
| Decorator | Original Class |
| --------- | -------------- |
| StringDecorator | String |
| InventoryDecorator | Inventory |
| WorldDecorator | World |
| CommandAssignement | Take a String and an implicit JavaPlugin. Used to sugar command executor assignement |
| EquipmentDecorator | EntityEquipment |
| VectorArithmetic | Vector |
| LocationDecorator | Location |
| BlockDecorator | Block |
| ItemDecorator | ItemStack |
| ObjectiveDecorator | Objective |

Decorators methods can be consulted in [the Scaladoc](https://www.javadoc.io/doc/io.github.iltotore/spigot-scala_2.13/latest/io/github/iltotore/scala/spigot/Implicits$.html)