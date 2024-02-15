### How to create new weapons and projectiles
#### Creating the Projectile
Right click the projectile.tscn and click "new inherited scene"
projectile.tscn is in 
**Game > Projectile > Definitions**

Name it <weapon*>Projectile
*(weapon is defined as the weapon name, capitalized per word)*

Put the new projectile in 
**Game > Projectile > Packed**

To edit the stats of the new projectile, make a new resource for the new projectile under the name "ProjectileStats". 

Name the resource as the corresponding ammo type and put it in 
**Game > Projectile > Resources**

You now have a new projectile.
#### Creating the Weapon
Right click the Gun.tscn file and click "new inherited scene"
Gun.tscn is in
**Game > Tools > Definitions**

Name it <weapon*>.tscn
*(weapon is defined as the weapon name again)*

Put the new weapon in
**Game > Tools > Packed

To edit the stats of the new gun, make a new resource for the new projectile under the name "GunStats".

Save it under
**Game > Tools > Resources**

You can edit the mag size, ammo reserve, reload speed, and weight of the weapon now.

#### Setting the weapon stats, projectile used, and sprite used
Double click the <weapon*>.tscn file.

To grab the new projectile, rag and drop the projectile to be used with the weapon from the **Projectile > Packed** folder into the sidebar.

To grab the weapon stats, drag and drop the weapon stats to be used with the weapon from 
**Tools > Packed** folder into the sidebar.

To get the tool texture, drag and drop the sprite to be used with the weapon from the 
**Assets > Weapons** folder.


### Note
Make sure to make the filenames connected to each other somehow to avoid confusion (maybe something like categorizing each file's name under a weapon name? For example, the weapon if the weapon is called "P90Weapon" then the projectile should be called "P90Projectile".)