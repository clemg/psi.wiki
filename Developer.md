# A quick tour of PsiStudio extensions:

## Where does it take place
Almost everything you will ever need to change is located in the `Sources/Visualization/Microsoft.Psi.Visualization.Windows` folder. This folder is responsible for the Microsoft.Psi.Visualization.Windows.dll file.

---
## How can I access my data?

### TLDR
#### Defining the types
To access you dataset and manipulate it inside PsiStudio, you first need to tell PsiStudio the type of your objects. You can find examples of types definition in the [PlayersData.cs](https://github.com/clemg/psi/blob/master/Sources/Visualization/Microsoft.Psi.Visualization.Windows/DataTypes/PlayersData.cs) file.

#### Using the types
When loading a dataset, PsiStudio receives a lot of data from all kind of different objects from your Unity recording. You need to tell PsiStudio what objects are mapped to what types, so that you will get provided Csharp objects at any time.

This takes place in the [pluginMap.cs](https://github.com/clemg/psi/blob/feature/playersdata-display/Sources/Visualization/Microsoft.Psi.Visualization.Windows/PluginMap.cs#L125) file.
This tells PsiStudio to map the list of PlayersData from the SynchroSession recording to a List of PlayersData object, the data type defined in the previous section.

### The complete way
<img width="381" alt="image" src="https://github.com/clemg/psi/assets/20095813/aa0d704c-93e6-474d-972d-cc5497a623de">

SourceStreamType is the registered type in the Dataset, but this type is not directly mapped to a Type inside PsiStudio.
We need to map it.

#### Troubleshoots
- If you see the SourceStreamType and an "object" type inside DataType, it's probably due to a bad mapping, and PsiStudio don't recognize it.

### Map SourceStreamType with DataType

Firstly, you have to reproduce the DataType you want (matching at least the SourceStreamType attributes).

```cs
[System.Serializable]
public class PlayersData
{
    public PositionData position;
    public RotationData rotation;
    public bool vad;
    public JVAData jvaEvent;

    // This getter is an example of a custom field
    public RotationData Rotation
    {
        get { return this.rotation; }
    }

    public PlayersData(PositionData pos, RotationData rot, bool v, JVAData jva)
    {
        position = pos;
        rotation = rot;
        vad = v;
        jvaEvent = jva;
    }
}
```

There are 2 ways to perform a mapping. 

#### First method (automatic)
The first one is automatically made by PsiStudio, you have nothing to do. If it's not working you can try the second method.

#### Second method (manual)
The second is to add manually in the /PluginMap.cs file.
Inside the `Initialize()` method, add the followed line with your parameters (at the end of the method before `this.IsInitialized = true`)

```cs
this.additionalTypeMappings.Add("<SourceStreamType>, <SourceStreamProjetName>, Version=<SourceStremProjectVersion>, Culture=neutral, PublicKeyToken=null]], mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089", typeof(<YourDataType>));

// Example for a List of PlayersData
this.additionalTypeMappings.Add("System.Collections.Generic.List`1[[DataAnalysis.PlayersData, SynchroSession, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null]], mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089", typeof(List<PlayersData>));
```

> `System.Collections.Generic.List`: Describer for List. <br>
> `DataAnalysis.PlayersData`: `PlayersData` type inside the namespace `DataAnalysis` (SourceStream)

---
## The visualization widget

Any visualization widget comes with at least 3 files, any with its own importance.

1. The visualization object: this file is responsible for creating the object at timestamp t to the correct object (VisualizationObjects/)
2. The visualization object view: this file is responsible for initializing the widget view (Views/Visuals(2|3)D/)
3. The actual WPF widget: this file is responsible for the widget behavior and look (Views/Visuals(2|3)D/)

### About the [visualization object](https://github.com/clemg/psi/blob/feature/playersdata-display/Sources/Visualization/Microsoft.Psi.Visualization.Windows/VisualizationObjects/PlayersDataVisualizationObject.cs)

### About the [visualization object view](https://github.com/clemg/psi/blob/feature/playersdata-display/Sources/Visualization/Microsoft.Psi.Visualization.Windows/Views/Visuals2D/PlayersDataVisualizationObjectView.xaml.cs)

### About the [wpf widget](https://github.com/clemg/psi/blob/feature/playersdata-display/Sources/Visualization/Microsoft.Psi.Visualization.Windows/Views/Visuals2D/PlayersDataVisualizationObjectView.xaml)

### OnPropertyChange

### DataMember / IgnoreDataMember




