# API

***

```java
package dev.drawethree.ultraprisonmines.api;

import dev.drawethree.ultraprisonmines.mine.Mine;
import org.bukkit.Location;

public interface UltraPrisonMinesAPI {

	/**
	 * Gets a Mine by name
	 * @param name
	 * @return Mine 
	 */
	Mine getMineByName(String name);

	/**
	 * Gets a Mine by location
	 * @param loc
	 * @return Mine
	 */
	Mine getMineAtLocation(Location loc);
}

```
