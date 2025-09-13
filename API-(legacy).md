**The API has been removed in versions 3.0.0 and above in favor of tags, recipes, and/or components**

All of these methods should be called on `DrinkingFlaskRegistry.INSTANCE` during initialization. The API should remain stable and backwards compatible within each major version number.

- `registerRemainder(Item input, Item remainder)`  
When pouring a stack of `input` into the flask, it should return the default stack of `remainder`
- `registerRemainderStack(Item input, ItemStack remainder)`  
When pouring a stack of `input` into the flask, it should return a copy of `remainder`
- `registerRemainder(Item input, ItemRemainderProvider provider)`  
When pouring a stack of `input` into the flask, it should return the default stack of the item returned by `provider.provideRemainder(inputStack)`
- `registerRemainderStack(Item input, ItemRemainderProvider provider)`  
When pouring a stack of `input` into the flask, it should return the stack returned by `provider.provideRemainder(inputStack)`
- `registerAction(Item input, TriConsumer<ItemStack, World, LivingEntity> action)`  
Specifies `action` should be called instead of `ItemStack.finishUsing()`.

## Example Code

```java
public void onInitialize() {
    // Pouring hot cocoa into the flask will return a glass bottle
    DrinkingFlaskRegistry.INSTANCE.registerRemainder(HOT_COCOA, Items.GLASS_BOTTLE);

    // Pouring warm cocoa into the flask will return two glass bottles
    DrinkingFlaskRegistry.INSTANCE.registerRemainderStack(WARM_COCOA, new ItemStack(Items.GLASS_BOTTLE, 2));

    // Pouring lukewarm cocoa into the flask will randomly return a glass bottle or a bucket
    DrinkingFlaskRegistry.INSTANCE.registerRemainder(LUKEWARM_COCOA, input -> Math.random() > 0.5 ? Items.GLASS_BOTTLE, Items.BUCKET);

    // Pouring cold cocoa into the flask will randomly return two glass bottles or a bucket
    DrinkingFlaskRegistry.INSTANCE.registerRemainderStack(COLD, input -> Math.random() > 0.5 ? new ItemStack(Items.GLASS_BOTTLE, 2) : new ItemStack(Items.BUCKET));

    // Drinking hot cocoa from a flask will set the user's health to 20
    DrinkingFlaskRegistry.INSTANCE.registerAction(HOT_COCOA, (stack, world, user) -> user.setHealth(20))
}
```