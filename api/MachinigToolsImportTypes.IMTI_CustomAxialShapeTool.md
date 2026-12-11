# <a id="MachinigToolsImportTypes_IMTI_CustomAxialShapeTool"></a> Interface IMTI\_CustomAxialShapeTool

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("614D665A-DAC0-4399-8E7C-D54D9455214D")]
public interface IMTI_CustomAxialShapeTool : IMTI_AxialToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_AxialToolItems](MachinigToolsImportTypes.IMTI\_AxialToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Properties

### <a id="MachinigToolsImportTypes_IMTI_CustomAxialShapeTool_OverallLength"></a> OverallLength

```csharp
double OverallLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_CustomAxialShapeTool_ToolGroup"></a> ToolGroup

```csharp
TMTI_AxialToolGroup ToolGroup { get; set; }
```

#### Property Value

 [TMTI\_AxialToolGroup](MachinigToolsImportTypes.TMTI\_AxialToolGroup.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_CustomAxialShapeTool_BeginGeneratrix"></a> BeginGeneratrix\(\)

```csharp
IMTI_PlanarCurveReceiver BeginGeneratrix()
```

#### Returns

 [IMTI\_PlanarCurveReceiver](MachinigToolsImportTypes.IMTI\_PlanarCurveReceiver.md)

