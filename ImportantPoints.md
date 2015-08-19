* **Brief Module description:** Skeleton is a module based application. Below is a brief description of module types.
 * Executable: "Skeleton" is the executable. This will run other modules as needed.
 * Implicitly linked modules: "SkeletonInterface" is the only module that will be loaded implicitly (during application loading). Both "Skeleton" and other modules can load this library.
 * Explicitly linked modules: "Skeleton" has two types of explicitly linked modules. Those are referred as plugins.
   * Static plugins: These plugins are required to run the application. They are loaded during application loading.
    * Dynamic plugins: These plugins are loaded by the user, as required.

**Note:** **Build all modules with same compiler:** All modules should be built using the same compiler. As exceptions can pass through module boundaries. For the dynamic plugins, it is OK to build them using different compiler as long as the user ensures that, these modules will not throw exceptions.

* **PluginInterface module:**
 * This is the only module that should be loaded implicitly.
 * PluginInterface provides various interfaces.
 * Any plugin that implements an interface from PluginInterface module, will also create the object of the class. That plugin will have soul ownership of the object.
 * PluginInterface will provide some routine functions to interact with these interfaces. All modules should use these routine APIs, as required. No class will get direct access to the interface implementation object (except of course for the module that implements and instantiates it).