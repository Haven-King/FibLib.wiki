# Creating a BlockFib
`public static void register(ServerWorld world, Block block, BlockFib fib)`
**Parameters**
<br>&nbsp;&nbsp;&nbsp;&nbsp;world - the world you want this Fib to be applied to
<br>&nbsp;&nbsp;&nbsp;&nbsp;block - the block you want to be fibbed
<br>&nbsp;&nbsp;&nbsp;&nbsp;fib   - the BlockFib object or lambda expression that represents your fib

Example:
```
  FibLib.register(world, Blocks.GRASS_BLOCK, 
    (state, player) -> Blocks.SAND.getDefaultState()
  );
```

This will display all grass blocks as sand blocks to all players. This, however, is only useful for static fibs. What if we want to fib to only *specific* players?
```
  FibLib.register(world, Blocks.GRASS_BLOCK, 
    (state, player) -> player.experienceLevel > 5 ? state : Blocks.SAND.getDefaultState()
  );
```

Now we will show sand to players level 5 and below, and grass to players above level five. This has the potential to be very useful, but with one small problem. Because FibLib is entirely server-side the client never knows when to fetch the updated blocks, so we have to create a Mixin as such:
```
@Mixin(ServerPlayerEntity.class)
public class ServerPlayerEntityMixin {
    // FibLib automatically updates in the ServerPlayerEntity constructor, so no need to do that

    @Inject(method = "addExperienceLevels", at = @At("TAIL"))
    public void updateOnLevelUp(int levels, CallbackInfo ci) {
        // If we need a blanket update:
        FibLib.update(((ServerPlayerEntity)(Object)this).getServerWorld());

        // If we only need to update certain blocks:
        FibLib.update(((ServerPlayerEntity)(Object)this).getServerWorld(), Blocks.GRASS_BLOCK);
    }
}
```

