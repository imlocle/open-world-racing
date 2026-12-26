# Local save system

Use versioned local snapshots under a platform user-data directory, proposed Godot `user://`. Store profile balance, unlocks, relationships, completed race transaction IDs, inventory, owned vehicles, and region state by stable IDs. Keep device settings in a separate settings file. Store content versions with references so a load can distinguish upgrades from missing definitions.

Serialize a consistent state revision. Allow one writer per slot. Write a bounded temporary file on the same volume, validate it, flush it as required for the durability target, and atomically replace the main file. Keep a last known good backup. Test interrupted writes and backup restoration. A failed save remains visible to the player.

Validate before applying migrations. Apply ordered migrations to a copy, preserve the original, and reject unknown future schema versions with a clear message. Keep unloaded vehicles and stored data when a package is absent. Block use of unresolved items and allow package restoration or explicit recovery choices. Gate reward, fee and install mutations as domain transactions so one saved revision contains all related changes.
