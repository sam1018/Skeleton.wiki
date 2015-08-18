* **Build all modules with same compiler:** All modules should be built using the same compiler. As exceptions can pass through module boundaries.

* **PluginInterface module:**
 * This is the only module that should be loaded statically.
 * PluginInterface provides various interfaces.
 * Any module that implements an interface from PluginInterface module, will also create the object of the class. That module will have soul ownership of the object.
 * PluginInterface will provide some routine functions to interact with the interface. All modules should use those routine APIs. No class will get direct access to the interface implementation object.