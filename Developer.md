## Register a new DataType in the application

### SourceStreamType and DataType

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

## Create a custom VisualizerPanel

### Create the VisualizationObjectView (WPF)

### Create the VisualizationObject

## How it's working 

### DataTemplate

### OnPropertyChange

### Bind Object data to View

### DataMember / IgnoreDataMember




