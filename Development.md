The easiest way to start developing with open\_iA is to write your own module.
First, make sure you have a [[working build environment set up for open_iA|Building open_iA]].

It will also help to familiarize yourself with our [[Coding Guidelines]] and our [[Branching Strategy]].

Here's a short tutorial on writing your own simple module:

1. Create a new folder in the `modules` subdirectory with the name of your module. Here we will use the name "Test"
2. In that new subdirectory, the creation of several new files is required:
  * Dependencies.cmake with the following content:

    ```
    # Modules which are used by the given module
    SET( DEPENDENCIES_MODULES
    )
    
    # Cmake defines which are used by the given module
    SET( DEPENDENCIES_CMAKE
    )
    
    # Libraries which are used by the module
    SET( DEPENDENCIES_LIBRARIES
    )
    
    # Toolkit directories
    SET( DEPENDENCIES_IA_TOOLKIT_DIRS
    )
    ```

    As you can see, all depency lists are empty, meaning our module doesn't have any dependencies (yet, you can add them later should the need arise).
  * CMakeLists.txt:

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

    Note that the class and file need to follow the convention of being named `iA<ModuleName>ModuleInterface` (with [.h|.cpp] suffix for the files).
  * The implementation for the module interface, iATestModuleInterface.cpp:

    ```
    #include "iATestModuleInterface.h"
    
    #include "mainwindow.h"
    
    void iATestModuleInterface::Initialize()
    {
    	QMenu * filtersMenu = m_mainWnd->getFiltersMenu();  // alternatively, you can use getToolsMenu() here if you want to add a tool
    	QAction * actionTest = new QAction( m_mainWnd );
    	actionTest->setText( QApplication::translate( "MainWindow", "Test", 0 ) );
    	AddActionToMenuAlphabeticallySorted(filtersMenu,  actionTest );
    	connect( actionTest, SIGNAL( triggered() ), this, SLOT( TestAction() ) );
    }
    
    void iATestModuleInterface::TestAction()
    {
    	QMessageBox::information(m_mainWnd, "Test Module", "This is the Test Module!");
    }
    ```

3. With these files created, open CMake, and configure open\_iA again. When it finished, you will see a new option pop up: `Module_Test`
4. Check this option and "Generate"
5. Build open\_iA in your preferred environment. A new shared library / dll will be created in the plugins subdirectory of the build folder.
6. Start open\_iA, and press the new entry "Test" in the filters menu

Congratulations, you have just finished your first open\_iA module!
Of course, this module does not yet do much.
We will expand it in the next step to access some of the API's that the core of open\_iA offers, for example for accessing the elements of a specific mdi child, its slicers, or even the magic lens inside these slicers.
