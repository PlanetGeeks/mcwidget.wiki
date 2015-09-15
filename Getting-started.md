## How to create an example gui ##
First we need to create the gui object where widgets (components on screen) must be added. In Minecraft we would have extended `GuiScreen` and we would have edited some of its methods to add our features. To use widgets we have to extend a sub-type of `GuiScreen` called `WidgetScreen`. This type is necessary if you want to add a widget to your gui. It's what connects the library's Gui system with the Minecraft's one.

We will start with creating a `WidgetScreen` object, which will be the entry point to our gui:

```java
package net.planetgeeks.minecraft.widget;

import net.planetgeeks.minecraft.widget.components.WidgetButton;
import net.planetgeeks.minecraft.widget.components.WidgetLabel;
import net.planetgeeks.minecraft.widget.components.WidgetPanel;
import net.planetgeeks.minecraft.widget.components.WidgetPanel.WidgetGenericPanel;
import net.planetgeeks.minecraft.widget.layout.Dimension;

public class GuiExample extends WidgetScreen
{
	private WidgetPanel panel;
	private WidgetLabel label;
	private WidgetButton button;
	
	@Override
	public void onScreenInit()
	{
		panel = new WidgetGenericPanel();
		label = new WidgetLabel();
		button = new WidgetButton();
		
		panel.setSize(new Dimension(200, 200));
		
		label.setWidth(80);
		label.setHeight(20);
		label.setX(10);
		label.setY(10);
		
		button.setWidth(80);
		button.setHeight(20);
		button.setX(10);
		button.setY(40);
		
		label.setText("Hello Label!");
		button.setText("Hello Button!");

		panel.add(label);
		panel.add(button);
		
		getContentPanel().add(panel);
	}
	
	@Override
	public void onScreenResize() {}
}


```

After extending WidgetScreen, we have to implement `onScreenResize()` and `onScreenInit()` methods.
We will see later the method `onScreenResize()` although its function is easy to understand.

Now we have to add our widgets to the screen. 

The screen comes with a default panel called content which have the size of the screen and can be retrieved with `getContentPanel()` method. This is the root widget of our screen and it doesn't have a parent (obviously). The default content panel of `WidgetScreen` is transparent. But if we want to put our widgets in the classic Minecraft panel we have to use a `WidgetGenericPanel` that is a `WidgetPanel` with a background texture that scales automatically when the panel grows or shrinks. 

So, we create a new `WidgetGenericPanel` and save it. Then we create other two widgets that will be added to the panel created before, respectively a `WidgetLabel` and a `WidgetButton`. 

```java
...
@Override
public void onScreenInit()
{
    panel = new WidgetGenericPanel();
    label = new WidgetLabel();
    button = new WidgetButton();
...
```

By default a `WidgetPanel` comes without a layout, this means that we have to set size and position of its widgets manually. 

We set the size of the textured panel that will contain the label and the button.

```java
...
    panel.setSize(new Dimension(200, 200));
...
```

We set the size of the panel because, as said before, the content panel where we are going to add our textured panel comes without a layout. The position of a Widget is by default set to {x=0,y=0}, so the panel will be drawn in the top left corner of the screen.

We do the same with the other widgets, specifying also their position relative to parent widget top left corner.

```java
...
    label.setWidth(80);
    label.setHeight(20);
    label.setX(10);
    label.setY(10);
		
    button.setWidth(80);
    button.setHeight(20);
    button.setX(10);
    button.setY(40);
...
```

In the latest snippet we used different methods to set the size than that used for the panel. They are an alternative to `setSize(Dimension)`. We can also set the position of a widget with `setPosition(Point)`.

Then we set the text of the label and the button.

```java
...
    label.setText("Hello Label!");
    button.setText("Hello Button!");
...
```

Finally we have to add all the widget to their respective parents. First we add our label and button to the textured panel and then we add this one to the content panel.

```java
...
    panel.add(label);
    panel.add(button);
		
    getContentPanel().add(panel);
...
```

Showing the gui is the same as showing a GuiScreen.

```java
...
    Minecraft.getMinecraft().displayGuiScreen(new GuiExample());
...
```

To test the code above we can call this when a keyboard button is pressed. But this is beyond the scope of this tutorial. This library is aimed at those who already are familiar with creating Minecraft's guis.