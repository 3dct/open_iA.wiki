Here's a short tutorial on writing a simple open\_iA module.

1. Create a new folder in the `modules` subdirectory of the open\_iA source directory, with the name of your module. Here we will use the name "Test".
2. In that new subdirectory, the creation of several new files is required:
  * Create an empty Dependencies.cmake file (we don't have any dependencies). You can add dependencies to libraries such as the CUDA library later, should the need arise. See other modules for how to specify dependencies, e.g. the [[ASTRAReconstruction module|https://github.com/3dct/open_iA/blob/develop/modules/AstraReconstruction/Dependencies.cmake]] with references to the ASTRA toolbox and CUDA.
  * Create a CMakeLists.txt with the following content:

    ```
    SET( MODULE_DESCRIPTION_OUT
        "Test module description"
        PARENT_SCOPE
    )
    SET( MODULE_DEFAULT_OPTION_VALUE_OUT OFF  PARENT_SCOPE)
    ```

    This file specifies a description of the module (line 2) and whether or not the module should be enabled or disabled by default (line 5, here we set it to disabled through "OFF").
 * A module interface iATestModuleInterface.h:

    ```
    #pragma once
    #include "iAModuleInterface.h"
    
    class iATestModuleInterface : public iAModuleInterface
    {
    	Q_OBJECT
    public:
    	void Initialize();
    private slots:
    	void TestAction();
    };
    ```

    Note that the class and file need to follow the convention of being named `iA<ModuleName>ModuleInterface` (with [.h|.cpp] suffix for the files). The <ModuleName> needs to be exactly the same as the name given to the subdirectory of the "module" folder - as you can see, in our case, ModuleName is 'Test'.
  * The implementation for the module interface, iATestModuleInterface.cpp:

    ```
    #include "iATestModuleInterface.h"
    
    #include "mainwindow.h"

    #include <QMessageBox>
    
    void iATestModuleInterface::Initialize()
    {
    	QMenu * filtersMenu = m_mainWnd->getFiltersMenu();  // alternatively, you can use getToolsMenu() here if you want to add a tool
    	QAction * actionTest = new QAction( m_mainWnd );
    	actionTest->setText( QApplication::translate( "MainWindow", "Test", 0 ) );
    	AddActionToMenuAlphabeticallySorted(filtersMenu,  actionTest, false );
    	connect( actionTest, SIGNAL( triggered() ), this, SLOT( TestAction() ) );
    }
    
    void iATestModuleInterface::TestAction()
    {
    	QMessageBox::information(m_mainWnd, "Test Module", "This is the Test Module!");
    }
    ```
    The `Initialize` method is called when the plugin gets loaded by open\_iA (which happens when the program starts). In our simple test module here, we add a single menu entry called "Test" to the filters menu, retrieved via the reference to the Main Window, given by the `m_mainWnd` variable inherited from the `ModuleInterface` class. By specifying `false` in the third parameter to  `AddActionToMenuAlphabeticallySorted` we say that the menu entry should not depend on the availability of an open file (if you say true here, the menu entry will only be enabled if a file is open). The added menu entry is linked to the method `TestAction` via the call to the `connect` method (inherited from `QObject`). In the `TestAction` we just open a simple information message box.

3. With these files created, open CMake, and configure open\_iA again. When it finished, you will see a new option pop up: `Module_Test`
4. Check this option and "Generate"
5. Build open\_iA in your preferred environment. A new shared library / dll will be created in the plugins subdirectory of the build folder.
6. Start open\_iA, and open the "Filters" menu. You should see a "Test" menu entry; when you click on this entry, a messagebox saying "This is a Test Module" should appear.

Congratulations, you have just finished your first open\_iA module!

Of course, this module does not yet do much.
The simplest thing a module can do is to add an image processing filter to open\_iA. This is what we will explore in the next section: [[Developing a filter module]].