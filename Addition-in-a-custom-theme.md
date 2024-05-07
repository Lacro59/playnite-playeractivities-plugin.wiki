You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **PlayerActivities**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                   |
| ------------------------------ | ---------------------- | ------------- | ------------------------------------------------------------- |
| EnableIntegrationActivities    | bool                   | false         | Parameters to display or not the player activities.           | 

### Plugin data for game selected

| CustomOption                   | Type            | Default       | Description                            |
| ------------------------------ | --------------- | ------------- | -------------------------------------- |
| HasData                        | bool            | false         | Indicates if the game has data.        |

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### Player activities
```
<ContentControl x:Name="PlayerActivities_PluginActivities" />
```