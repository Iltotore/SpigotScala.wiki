SpigotScala provides syntactic sugar for Bukkit factory methods.

# Example
```scala
val player = Player("Il_totore") //Alias of Bukkit.getPlayer
val inventory = Inventory(null, 9, "Title") //Alias of Bukkit.createInventory
```

These methods don't return a subtype/wrapper but they directly return the desired type. For example, `Player("name")` returns an instance of `org.bukkit.Player`.


# List of wrapped factory methods

| Sugared method | Bukkit's original |
| -------------- | ----------------- |
| Inventory(owner: InventoryHolder, size: Int, title: String) | Bukkit.createInventory(owner: InventoryHolder, size: Int, title: String) |
| Inventory(owner: InventoryHolder, type: I, title: String) | Bukkit.createInventory(owner: InventoryHolder, size: Int, title: String) |
| OfflinePlayer(id: UUID) | Bukkit.getOfflinePlayer(id: UUID) |
| Player(name: String) | Bukkit.getPlayer(name: String) |
| Player(id: UUID) | Bukkit.getPlayer(id: UUID) |
| World(name: String) | Bukkit.getWorld(name: String) |
| World(id: UUID) | Bukkit.getWorld(id: UUID) |
| WorldLocation(x: Double, y: Double, z: Double, yaw: Float = 0, pitch: Float = 0)(implicit world: World) | new Location(x: Double, y: Double, z: Double, yaw: Float, pitch: Float) |

**Note: Default arguments (`param: Foo = something`) are optionals. If you don't assign a new value explicitly (`param = anotherThing`), the default value (here `something`) will be passed.**

**Note: Implicit parameters marked by the `implicit` keyword mean there in no need to pass an argument for this parameter explicitly. You can use an implicit variable:**

```scala
implicit val world: World = World("world")

val loc = WorldLocation(0, 0, 0) //Alias of new Location(world, 0, 0, 0, 0, 0)
```