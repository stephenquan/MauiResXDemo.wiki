# The ResXManager

The [ResXManager](https://github.com/dotnet/ResXResourceManager) by Tom Englert offers one of the best comprehensive Visual Studio extensions for handling localization. It has plenty of features, but, the most amazing feature is the ability to swap out the built-in ResXCodeFileGenerator with a Text template generator which means the .Designer.cs files you get during design time can have MVVM features in it that the default one does not.

# Changing the default .Designer.cs file

The following example demonstrates two implementations of a .resx .Designer.cs file. The first version represents the built-in implementation, where all properties are static and no change notifications are provided. The second version includes an object that implements INotifyPropertyChanged and an Invalidate() method, which can be used to signal changes in localized strings while the app is running.

Here's a representation of the build-in Visual Studio .Designer.cs file:

```c#
public class AppStrings
{
    public static ResourceManager ResourceManager { get; }
    public static CultureInfo Culture { get; set; }
    public static string LBL_HELLO { get; } // "Hello, World!"
    public static string LBL_WELCOME { get; } // "Welcome to .NET MAUI"
    public static string BTN_CLICK_ME { get; } // "Click me"
}
```

Here's a representation of a customized .Designer.cs file with the INotifyPropertyChanged interface:

```c#
public static class AppStrings
{
    public static Instance AppStringsObj { get; } = new AppStringsObj();
    public static ResourceManager ResourceManager => Instance.ResourceManager;
    public static CultureInfo Culture
    {
        get => Instance.Culture;
        set => Instance.Culture = value;
    }
    public static string LBL_HELLO => Instance.LBL_HELLO;
    public static string LBL_WELCOME => Instance.LBL_WELCOME;
    public static string BTN_CLICK_ME => Instance.BTN_CLICK_ME;
    public static void Invalidate() => Instance.Invalidate();
}

public class AppStringsObj : INotifyPropertyChanged
{
    public ResourceManager ResourceManager { get; }
    public CultureInfo Culture { get; set; }
    public string LBL_HELLO { get; } // "Hello, World!"
    public string LBL_WELCOME { get; } // "Welcome to .NET MAUI"
    public string BTN_CLICK_ME { get; } // "Click me"
    public void Invalidate() => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(string.Empty));
    public event PropertyChangedEventHandler PropertyChanged;
}
```

# Tutorial

I've created a [Tutorial](Tutorial) that guides you through installing ResXManager, swapping out the default .resx code generator, and customizing it.

# Contact Me

Feel free to leave me a comment either by:
 - Creating a discussion in https://github.com/stephenquan/MauiResXDemo/discussions
 - Raising an issue in https://github.com/stephenquan/MauiResXDemo/issues

# References
 - Tom Englert (Mar 3, 2025), "ResXResourceManager v1.90 on GitHub", https://github.com/dotnet/ResXResourceManager
 - David Britch & Genevieve Warren (Nov 11, 2024), ".NET MAUI 9, Fundamentals, Localization", https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/localization?view=net-maui-9.0
 - Gerald Versluis (Jan 14, 2023), "Localization in .NET MAUI - Adding Multi-Language to Your Apps", https://www.youtube.com/watch?v=cf4sXULR7os
 - Johan Svensson (Feb 24, 2025), "LocalizationResourceManager.Maui v1.2.2", https://github.com/SirJohnK/LocalizationResourceManager.Maui