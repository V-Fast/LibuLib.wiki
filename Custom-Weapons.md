# LibuWeapon

**LibuWeapon** has 3 sub-classes  
- [LibuSword](#libusword-and-libuaxe)
- [LibuAxe](#libusword-and-libuaxe)
- [LibuThrowable](#libuthrowable)

## LibuSword and LibuAxe
The **LibuSword** and **`LibuAxe`** sub-classes have the same parameters and work the same way.

Here is how to make the both of them:
```java
// Sword - without variables
public static final LibuWeapon.LibuSword SWORD = new LibuWeapon.LibuSword(attackDamage, attackSpeed, durability, settings);

// Axe - with variables
public static final LibuWeapon.LibuAxe AXE = new LibuWeapon.LibuAxe(3.5f, 1.8f, 1000, new Item.Settings());
```

Both the `SWORD` and `AXE` variables make their respective item with their statistics.

## LibuThrowable
⚠️ **BROKEN RIGHT NOW. DO NOT USE.**  
The **LibuThrowable** sub-class is a whole lot different.

There are 2 ways to create a **LibuThrowable**:

Recommended way: 
```java
// Throwable - without variables
private static final LibuProjectile.ProjectileInfo INFO = new ProjectileInfo(damage, itemStack, dropOnHit);
public static final LibuWeapon.LibuThrowable THROWABLE_A = new LibuWeapon.LibuThrowable(damage, dropOnHit, settings);

// Throwable - with variables
private static final LibuProjectile.ProjectileInfo projectileInfo = new ProjectileInfo(1, MyItemStack, false);
public static final LibuWeapon.LibuThrowable THROWABLE_B = new LibuWeapon.LibuThrowable(projectileInfo.damage, projectileInfo.dropOnHit, new Item.Settings());
```

Not recommended way: 
```java
// Throwable - without variables
public static final LibuWeapon.LibuThrowable THROWABLE_A = new LibuWeapon.LibuThrowable(damage, dropOnHit, settings);

// Throwable - with variables
public static final LibuWeapon.LibuThrowable THROWABLE_B = new LibuWeapon.LibuThrowable(1, false, new Item.Settings());
THROWABLE_B.setProjectileInfo(new LibuProjectile.ProjectileInfo(1, MyItemStack, false));
```

The `dropOnHit` boolean defines if the throwable item drops after it hits **anything**.