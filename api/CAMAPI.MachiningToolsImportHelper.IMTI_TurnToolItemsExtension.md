# <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension"></a> Class IMTI\_TurnToolItemsExtension

Namespace: [CAMAPI.MachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.md)  
Assembly: STMachiningToolsImportHelper.dll  

```csharp
public static class IMTI_TurnToolItemsExtension
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IMTI\_TurnToolItemsExtension](CAMAPI.MachiningToolsImportHelper.IMTI\_TurnToolItemsExtension.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension_GetDimensions_MachinigToolsImportTypes_IMTI_TurnToolItems_"></a> GetDimensions\(IMTI\_TurnToolItems\)

```csharp
public static IMTI_TurnToolDimensions GetDimensions(this IMTI_TurnToolItems tool)
```

#### Parameters

`tool` [IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI_TurnToolItems.md)

#### Returns

 [IMTI\_TurnToolDimensions](MachinigToolsImportTypes.IMTI_TurnToolDimensions.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension_GetDirections_MachinigToolsImportTypes_IMTI_TurnToolItems_"></a> GetDirections\(IMTI\_TurnToolItems\)

```csharp
public static IMTI_TurnToolDirections GetDirections(this IMTI_TurnToolItems tool)
```

#### Parameters

`tool` [IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI_TurnToolItems.md)

#### Returns

 [IMTI\_TurnToolDirections](MachinigToolsImportTypes.IMTI_TurnToolDirections.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension_GetHandType_MachinigToolsImportTypes_IMTI_TurnToolItems_"></a> GetHandType\(IMTI\_TurnToolItems\)

```csharp
public static IMTI_TurnToolHand GetHandType(this IMTI_TurnToolItems tool)
```

#### Parameters

`tool` [IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI_TurnToolItems.md)

#### Returns

 [IMTI\_TurnToolHand](MachinigToolsImportTypes.IMTI_TurnToolHand.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension_GetOverhang_MachinigToolsImportTypes_IMTI_TurnToolItems_"></a> GetOverhang\(IMTI\_TurnToolItems\)

```csharp
public static IMTI_TurnToolOverhang GetOverhang(this IMTI_TurnToolItems tool)
```

#### Parameters

`tool` [IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI_TurnToolItems.md)

#### Returns

 [IMTI\_TurnToolOverhang](MachinigToolsImportTypes.IMTI_TurnToolOverhang.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_TurnToolItemsExtension_GetToolingPoints_MachinigToolsImportTypes_IMTI_TurnToolItems_"></a> GetToolingPoints\(IMTI\_TurnToolItems\)

ToolingPoints has two objects with index = 0 - the first point, and with index = 1 - the second point

```csharp
public static IMTI_TurnToolToolingPoints GetToolingPoints(this IMTI_TurnToolItems tool)
```

#### Parameters

`tool` [IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI_TurnToolItems.md)

#### Returns

 [IMTI\_TurnToolToolingPoints](MachinigToolsImportTypes.IMTI_TurnToolToolingPoints.md)

