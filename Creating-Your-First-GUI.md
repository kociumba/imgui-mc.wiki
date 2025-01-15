# Creating a Simple GUI with ImGui-Mc  

In this tutorial, we’ll learn how to:  
1. Create a simple GUI with text.  
2. Understand ImGui Window Flags and how to use them effectively.  

Let’s dive in!  

---

## Step 1: Setting Up Your Class  
First, create a new class in your **CLIENT** folder. This folder is typically where client-side logic resides. Make sure the file is properly structured and in the correct package.  

For this example, let’s create a class called `myscreen`.  

Here’s an example folder structure:  
`src/client/java/Your Package Name/myscreen.java`

---

## Step 2: Importing Necessary Packages  
Add the following imports to your class file. These are the essential components for creating an ImGui GUI:  

```java
import imgui.flag.ImGuiWindowFlags; // We'll discuss this later
import net.minecraft.text.Text;
import xyz.breadloaf.imguimc.screen.ImGuiScreen;
import xyz.breadloaf.imguimc.screen.ImGuiWindow;
import xyz.breadloaf.imguimc.theme.ImGuiDarkTheme;

import java.util.List;
```

After adding the imports, your class should look like this:
```java
package your.package.name;

import imgui.flag.ImGuiWindowFlags;
import net.minecraft.text.Text;
import xyz.breadloaf.imguimc.screen.ImGuiScreen;
import xyz.breadloaf.imguimc.screen.ImGuiWindow;
import xyz.breadloaf.imguimc.theme.ImGuiDarkTheme;

import java.util.List;

public class myscreen {

}
```

---

## Step 3: Extending **ImGuiScreen**
To create a GUI using ImGui-Mc, your class must extend ImGuiScreen. This allows you to build and render custom GUIs in Minecraft.

Update your class declaration like so:
```java
public class myscreen extends ImGuiScreen {
```

--- 

## Step 4: Creating the GUI
Now we’ll define the actual GUI. Start by creating a constructor for your class:
```java
public myscreen() {
    super(Text.literal("My Amazing Window!"), true);
}
```
This constructor initializes the screen with a title and enables interaction.
Make sure "myscreen" is replaced with your class name!

## Adding GUI Elements
To add GUI components, override the initImGui method. Here’s how it should look:

```java
@Override
protected List<ImGuiWindow> initImGui() {
    return List.of(
            new ImGuiWindow(
                    new ImGuiDarkTheme(), // The Theme
                    Text.literal("Welcome To My Amazing Window!"), // This is Window Name
                    () -> {
                        // Code for GUI functionality goes here
                        ImGui.text("Welcome To My Amazing Window!")
                    },
                    // This Is CanClose, if it's true it means you can close the window, if it's false it means you can't close the window
                    true,
                    // ImGuiWindowFlags. For Now is None. But There are alot of Stuff you can use to customize your own unique GUI! 
                    ImGuiWindowFlags.None 
            )
            // any other windows you want to create
    );
}
```

---
## Step 5: Complete Code

Here’s the final code for your class:
```java
package your.package.name.client;

import imgui.flag.ImGuiWindowFlags;
import net.minecraft.text.Text;
import xyz.breadloaf.imguimc.screen.ImGuiScreen;
import xyz.breadloaf.imguimc.screen.ImGuiWindow;
import xyz.breadloaf.imguimc.theme.ImGuiDarkTheme;

import java.util.List;

public class myscreen extends ImGuiScreen {

    public myscreen () {
        super(Text.literal("My Amazing Window!"), true);
    }

    @Override
    protected List<ImGuiWindow> initImGui() {
        return List.of(
                new ImGuiWindow(
                        new ImGuiDarkTheme(),
                        Text.literal("Welcome To My Amazing Window!"),
                        () -> {
                            // Code for GUI functionality goes here
                            ImGui.text("Welcome To My Amazing Window!")
                        },
                        true,
                        ImGuiWindowFlags.None
                )
        );
    }
}
```
