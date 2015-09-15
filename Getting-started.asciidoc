Mcwidget is based on Minecraft Gui system.

Widgets can be used by types that extend WidgetScreen (or WidgetContainer).

'''java
package net.planetgeeks.minecraft.widget;

import net.planetgeeks.minecraft.widget.components.WidgetButton;
import net.planetgeeks.minecraft.widget.components.WidgetLabel;
import net.planetgeeks.minecraft.widget.components.WidgetPanel;
import net.planetgeeks.minecraft.widget.components.WidgetPanel.WidgetGenericPanel;
import net.planetgeeks.minecraft.widget.layout.Dimension;

public class TestGui extends WidgetScreen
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
		
		label.setText("Hello Label!");
		label.setWidth(80);
		label.setHeight(20);
		label.setX(10);
		label.setY(10);
		
		button.setText("Hello Button!");
		button.setWidth(80);
		button.setHeight(20);
		button.setX(10);
		button.setY(40);
		
		panel.add(label);
		panel.add(button);
		
		getContentPanel().add(panel);
	}
	
	@Override
	public void onScreenResize() {}
}
'''