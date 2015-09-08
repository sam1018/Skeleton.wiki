* Module dependencies:
 * Vitals is loaded first
 * UI is loaded later
 * Vitals classes will have longer lifetime than UI classes. They will be created before and destroyed after UI classes.

* **Brief Module description:** Skeleton is a module based application. Below is a brief description of module types.
 * Executable: "Skeleton" is the executable. This will run other modules as needed.
 * Implicitly linked modules: "SkeletonInterface" is the only module that will be loaded implicitly (during application loading). Both "Skeleton" and other modules can load this library.
 * Explicitly linked modules: "Skeleton" has two types of explicitly linked modules. Those are referred as plugins.
   * Static plugins: These plugins are required to run the application. They are loaded during application loading.
    * Dynamic plugins: These plugins are loaded by the user, as required.

**Note:** **Build all modules with same compiler:** All modules should be built using the same compiler. As exceptions can pass through module boundaries. For the dynamic plugins, it is OK to build them using different compiler as long as the user ensures that, these modules will not throw exceptions.

* **XXXXWindow and XXXXWindowImpl classes in QTUI module:** QTUI module contains some classes like the following, XXXXWindow and XXXXWindowImpl. A brief discussion on them:
 * **XXXXWindow:** They are the implementation for the interface class GUI::IXXXXWindow. These interface classes reside in PluginInterface module. Instance for these classes are created in MainWindow class. PluginInterface class provides some routine functions, so that they can be interacted with throughout the whole application.
 * **XXXXWindowImpl:** These class are created by XXXXWindow. These are the actual QT windows or widgets. Although the name implies window, they can be QT window or widget or anything else, as long as MainWindowImpl can use them.
 * XXXXWindow class can use QT class directly, without using a XXXXWindowImpl class, if that serves his purpose. And Later, if needed, he can create XXXXWindowImpl and use it instead. That should be a simple transition, as XXXXWindowImpl should inherit from that QT control that he is replacing.
 * Exception: MainWindow and CoreGUIApplication don't exactly follow the above design. Like, their instances are created from QTUIGlobalData.