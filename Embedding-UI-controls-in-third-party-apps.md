(This is overcomplicated; I hope to [add some dependency properties on both controls](https://github.com/zspitz/ANTLR4ParseTreeVisualizer/issues/61) to make this easier.)

You can embed the visualizer UI in your own applications:

1. Install the [ParseTreeVisualizer.UI.Standard](https://www.nuget.org/packages/ParseTreeVisualizer.UI.Standard/) NuGet package if you're using [Antlr.Runtime.Standard](https://www.nuget.org/packages/Antlr4.Runtime.Standard/); or the [ParseTreeVisualizer.UI.Legacy](https://www.nuget.org/packages/ParseTreeVisualizer.UI.Legacy/) if you're using the older [Antlr.Runtime](https://www.nuget.org/packages/Antlr4.Runtime/).
1. Add the `ParseTreeVisualizer.VisualizerControl` to your XAML.
1. Create an instance of `ParseTreeVisualizer.Serialization.VisualizerData`; pass a `string`, `Antlr.Runtime.BufferedTokenStream`, or `Antlr.Runtime.RuleContext`, or a derived instance, into the constructor.
1. Create an instance of `ParseTreeVisualizer.Serialization.Config`; set the options on this instance.
1. Create an instance of `ParseTreeVisualizer.VisualizerDataViewModel` using the above `VisualizerData` and `Config`.
1. Set the `VisualizerDataViewModel` instance as the `DataContext` of the control.

You can also similarly embed the settings control:

1. Add the `ParseTreeVisualizer.SettingsControl` to your XAML.
1. Get an instance of `ParseTreeVisualizer.Serialization.Config`.
1. Create an instance of `ParseTreeVisualizer.ConfigViewModel` from the `Config` and `VisualizerData`.
1. Set the `ConfigViewModel` as the `DataContext` of the settings control.