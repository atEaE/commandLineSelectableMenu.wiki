## Simple Menu
This is the simplest way to implement a SelectableMenu.

```.cs
using CommandLineSelectableMenu;
using System;

public class Program
{
    public static void Main(string[] args)
    {
        // create selectable menu instance.
        var selectableMenu = new SelectableMenu<Action>();

        // add menu item.
        selectableMenu.Add("Choose item A?", () => { Console.WriteLine("A Selected!!"); });
        selectableMenu.Add("Choose item B?", () => { Console.WriteLine("B Selected!!"); });
        selectableMenu.Add("Choose item C?", () => { Console.WriteLine("C Selected!!"); });
        selectableMenu.Add("Choose item D?", () => { Console.WriteLine("D Selected!!"); });

        // draw selectable menu on console.
        var item = selectableMenu.Draw();
        item.Invoke();
    }
}
```

![simple](https://github.com/atEaE/commandLineSelectableMenu/blob/master/docs/wiki/simple.gif)

When no options are set, a SelectableMenu with arrows will be displayed.  
The color of the selected object will not be changed.  
Also, the selected menu will not be cleared and will remain in the console.  


## Custom Menu1(Change arrow type  & Color when selected)
If you want to change the color of the selection, set Option.

```.cs
using CommandLineSelectableMenu;
using System;

public class Program
{
    public static void Main(string[] args)
    {
        // create options.
        //
        // 1. When selected, thr color is green.
        // 2. Arrow type asterisk.
        var options = new SelectableMenuOptions()
        {
            SelectedType = new ArrowSelectedType()
            {
                SelectedColor = ConsoleColor.Green,
                ArrowType = ArrowType.Asterisk,
            },
        };
        
        // create selectable menu instance.
        var selectableMenu = new SelectableMenu<Action>(options);

        // add menu item.
        selectableMenu.Add("Choose item A?", () => { Console.WriteLine("A Selected!!"); });
        selectableMenu.Add("Choose item B?", () => { Console.WriteLine("B Selected!!"); });
        selectableMenu.Add("Choose item C?", () => { Console.WriteLine("C Selected!!"); });
        selectableMenu.Add("Choose item D?", () => { Console.WriteLine("D Selected!!"); });

        // draw selectable menu on console.
        var item = selectableMenu.Draw();
        item.Invoke();
    }
}
```

![arrow-chg](https://github.com/atEaE/commandLineSelectableMenu/blob/master/docs/wiki/arrow-chg.gif)

## Custom Menu2(No selection arrows & Color when selected)
Select `ColorSelectedType` if you want to remove the arrow.

```.cs
using CommandLineSelectableMenu;
using System;

public class Program
{
    public static void Main(string[] args)
    {
        // create options.
        //
        // 1. When selected, thr color is green.
        // 2. No selection arrows
        var options = new SelectableMenuOptions()
        {
            SelectedType = new ColorSelectedType()
            {
                SelectedColor = ConsoleColor.Green,
            },
        };
        
        // create selectable menu instance.
        var selectableMenu = new SelectableMenu<Action>(options);

        // add menu item.
        selectableMenu.Add("Choose item A?", () => { Console.WriteLine("A Selected!!"); });
        selectableMenu.Add("Choose item B?", () => { Console.WriteLine("B Selected!!"); });
        selectableMenu.Add("Choose item C?", () => { Console.WriteLine("C Selected!!"); });
        selectableMenu.Add("Choose item D?", () => { Console.WriteLine("D Selected!!"); });

        // draw selectable menu on console.
        var item = selectableMenu.Draw();
        item.Invoke();
    }
}
```

![color-only](https://github.com/atEaE/commandLineSelectableMenu/blob/master/docs/wiki/color-only.gif)

## Custom Menu3(Clear menu after selection)
Setting `IsClearAfterSelection = true` allows you to clear the menu after selection.

```.cs
using CommandLineSelectableMenu;
using System;

public class Program
{
    public static void Main(string[] args)
    {
        // create options.
        //
        // 1. When selected, clear menu.
        var options = new SelectableMenuOptions()
        {
            IsClearAfterSelection = true
        };
        
        // create selectable menu instance.
        var selectableMenu = new SelectableMenu<Action>(options);

        // add menu item.
        selectableMenu.Add("Choose item A?", () => { Console.WriteLine("A Selected!!"); });
        selectableMenu.Add("Choose item B?", () => { Console.WriteLine("B Selected!!"); });
        selectableMenu.Add("Choose item C?", () => { Console.WriteLine("C Selected!!"); });
        selectableMenu.Add("Choose item D?", () => { Console.WriteLine("D Selected!!"); });

        // draw selectable menu on console.
        var item = selectableMenu.Draw();
        item.Invoke();
    }
}
```

![clear-menu](https://github.com/atEaE/commandLineSelectableMenu/blob/master/docs/wiki/clear-menu.gif)
