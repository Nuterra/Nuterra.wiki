Blocks have a set of events that they can listen to in order to react to things that happen in the game.

Some of these are *pool delegates*, these are executed by the pooling system that spawns in blocks.
Pool delegates are automatically hooked up by the pooling system. These methods can be defined on any 

```csharp
void OnPool();
void PrePool();
void OnSpawn(); // Executed when the block is brought into existence in the world
void OnRecycle(); // Executed when the block leaves the world
```