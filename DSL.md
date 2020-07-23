SpigotScala provides custom DSLs to make your code more readable.

# SpigotRunnable
The SpigotRunnable is a new control structure for the `BukkitRunnable` class.

## Examples
Here is an example of a SpigotRunnable executing `Bukkit.broadcastMessage("second")` each 20 ticks.
```scala
SpigotRunnable {
  Bukkit.broadcastMessage("second")
} each 20 now plugin
//Keep in mind you can store the given SpigotRunnable. The `now(plugin)` method launches the task.
```

Here is an example of a SpigotRunnable executing one time `Bukkit.broadcastMessage("10 seconds later")` after 200 ticks (= 10s).
```scala
SpigotRunnable {
  Bukkit.broadcastMessage("10 seconds later")
} after 200 now plugin
```

Here is another example representing a SpigotRunnable executing `Bukkit.broadcastMessage("hey")` after 60 (= 3s) ticks and then each 20 ticks (= 1s)
```scala
SpigotRunnable {
  Bukkit.broadcastMessage("hey")
} each 20 after 60 now plugin
```

**Note: SpigotScala provides a timer DSL using SpigotTimer.**

## Main Methods

| Signature | Description |
| --------- | ----------- |
| after(ticks: Long) | Set the delay before executing the task. |
| each(ticks: Long) | Set the delay between each task execution. The task will be executed using `runTaskTimer` |
| now(plugin: JavaPlugin) | Execute this SpigotRunnable |