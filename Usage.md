* Export theme as Xaml file (e.g. `MyTheme.xaml`).

* Add exported Xaml file (e.g. `MyTheme.xaml`) to your `Avalonia` application project.

* Add `DefaultThemeAddons.xaml` file to your project (copy from `ThemeEditor` project folder).

* Update `Styles` collection in `App.xaml` (replace `YourApp` with your project name).

```XAML
<Application xmlns="https://github.com/avaloniaui">
    <Application.Styles>
        <StyleInclude Source="resm:Avalonia.Themes.Default.DefaultTheme.xaml?assembly=Avalonia.Themes.Default"/>
        <!--<StyleInclude Source="resm:Avalonia.Themes.Default.Accents.BaseLight.xaml?assembly=Avalonia.Themes.Default"/>-->
        <StyleInclude Source="resm:YourApp.DefaultThemeAddons.xaml?assembly=YourApp"/>
        <StyleInclude Source="resm:YourApp.MyTheme.xaml?assembly=YourApp"/>
    </Application.Styles>
</Application>
```

* Set `UserControl` or `Window` properties.

You have to set style in your application for `UserControl` or `Window` to apply theme depending if want to style entire window or only part of the window e.g. user control.

```XAML
<UserControl xmlns="https://github.com/avaloniaui"
             Background="{DynamicResource ThemeBackgroundBrush}"
             TextBlock.Foreground="{DynamicResource ThemeForegroundBrush}"
             TextBlock.FontSize="{DynamicResource FontSizeNormal}">
</UserControl>
```

```XAML
<Window xmlns="https://github.com/avaloniaui"
        Background="{DynamicResource ThemeBackgroundBrush}"
        TextBlock.Foreground="{DynamicResource ThemeForegroundBrush}"
        TextBlock.FontSize="{DynamicResource FontSizeNormal}">
</Window>
```