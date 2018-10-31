### AccessText

You have to set style in your application to apply theme.

```XAML
<Style Selector="AccessText">
    <Setter Property="TextBlock.Foreground" Value="{DynamicResource ThemeForegroundBrush}"/>
    <Setter Property="TextBlock.FontSize" Value="{DynamicResource FontSizeNormal}"/>
</Style>
```

### Border

You have to set style in your application to apply theme.

```XAML
<Style Selector="Border">
    <Setter Property="Background" Value="{DynamicResource ThemeBackgroundBrush}"/>
    <Setter Property="BorderBrush" Value="{DynamicResource ThemeBorderMidBrush}"/>
    <Setter Property="BorderThickness" Value="{DynamicResource ThemeBorderThickness}"/>
</Style>
```

### TextBlock

The Foreground brush is hard-coded.

```C#
public static readonly AttachedProperty<IBrush> ForegroundProperty =
    AvaloniaProperty.RegisterAttached<TextBlock, Control, IBrush>(
        nameof(Foreground),
        Brushes.Black,
        inherits: true);
```

You have to set style in your application to apply theme.

```XAML
<Style Selector="TextBlock">
    <Setter Property="TextBlock.Foreground" Value="{DynamicResource ThemeForegroundBrush}"/>
    <Setter Property="TextBlock.FontSize" Value="{DynamicResource FontSizeNormal}"/>
</Style>
```

### TextBox

You have to set style in your application to apply theme.

```XAML
<Style Selector="TextBox">
    <Setter Property="TextBlock.Foreground" Value="{DynamicResource ThemeForegroundBrush}"/>
    <Setter Property="TextBlock.FontSize" Value="{DynamicResource FontSizeNormal}"/>
</Style>
```

### MenuItem

You have to set style in your application to apply theme.

```XAML
<Style Selector="MenuItem">
    <Setter Property="TextBlock.Foreground" Value="{DynamicResource ThemeForegroundBrush}"/>
    <Setter Property="TextBlock.FontSize" Value="{DynamicResource FontSizeNormal}"/>
</Style>
```

### ToolTip

When you only set `ToolTip.Tip` content to text like this `<Border ToolTip.Tip="This is a ToolTip">` the theme font size and brush are not applied to the tooltip.

You have to set style in your application to apply theme.

```XAML
<Style Selector="ToolTip">
    <Setter Property="TextBlock.Foreground" Value="{DynamicResource ThemeForegroundBrush}"/>
    <Setter Property="TextBlock.FontSize" Value="{DynamicResource FontSizeNormal}"/>
</Style>
```

## Fonts

The `FontSizeSmall`, `FontSizeNormal` and `FontSizeLarge` dynamic resource is not used consistently across default theme.

### FontSizeNormal

Some control templates do not handle correctly increased font sizes (e.g. change FontSizeNormal to 28).

* ButtonSpinner
* Calendar
* NumericUpDown