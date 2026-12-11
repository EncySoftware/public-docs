# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems"></a> Interface ICamIpcModelFormerWithProbingItems

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("E231D057-AE3D-4D8B-8102-B2C5EA99A492")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithProbingItems
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_TemplateLibraryCount"></a> TemplateLibraryCount

```csharp
int TemplateLibraryCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddBossCycle"></a> AddBossCycle\(\)

```csharp
ICamIpcBossProbingCycle AddBossCycle()
```

#### Returns

 [ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddCycleByTemplate_System_String_"></a> AddCycleByTemplate\(string\)

```csharp
ICamIpcProbingModelItem AddCycleByTemplate(string TemplateFileName)
```

#### Parameters

`TemplateFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddDoubleWallExternalCornerCycle"></a> AddDoubleWallExternalCornerCycle\(\)

```csharp
ICamIpcDoubleWallExternalCornerCycle AddDoubleWallExternalCornerCycle()
```

#### Returns

 [ICamIpcDoubleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallExternalCornerCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddDoubleWallInternalCornerCycle"></a> AddDoubleWallInternalCornerCycle\(\)

```csharp
ICamIpcDoubleWallInternalCornerCycle AddDoubleWallInternalCornerCycle()
```

#### Returns

 [ICamIpcDoubleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallInternalCornerCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddExternalRectangleCycle"></a> AddExternalRectangleCycle\(\)

```csharp
ICamIpcExternalRectangleProbingCycle AddExternalRectangleCycle()
```

#### Returns

 [ICamIpcExternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcExternalRectangleProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddFrameOutputCycle"></a> AddFrameOutputCycle\(\)

```csharp
ICamIpcFrameOutputProbingCycle AddFrameOutputCycle()
```

#### Returns

 [ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddGrooveCycle"></a> AddGrooveCycle\(\)

```csharp
ICamIpcGrooveProbingCycle AddGrooveCycle()
```

#### Returns

 [ICamIpcGrooveProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddGrooveProtectedCycle"></a> AddGrooveProtectedCycle\(\)

```csharp
ICamIpcGrooveProbingProtectedCycle AddGrooveProtectedCycle()
```

#### Returns

 [ICamIpcGrooveProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingProtectedCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddGroup"></a> AddGroup\(\)

```csharp
ICamIpcProbingModelItem AddGroup()
```

#### Returns

 [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddHoleCycle"></a> AddHoleCycle\(\)

```csharp
ICamIpcHoleProbingCycle AddHoleCycle()
```

#### Returns

 [ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddHoleProtectedCycle"></a> AddHoleProtectedCycle\(\)

```csharp
ICamIpcHoleProbingProtectedCycle AddHoleProtectedCycle()
```

#### Returns

 [ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddInternalRectangleCycle"></a> AddInternalRectangleCycle\(\)

```csharp
ICamIpcInternalRectangleProbingCycle AddInternalRectangleCycle()
```

#### Returns

 [ICamIpcInternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddInternalRectangleProtectedCycle"></a> AddInternalRectangleProtectedCycle\(\)

```csharp
ICamIpcInternalRectangleProbingProtectedCycle AddInternalRectangleProtectedCycle()
```

#### Returns

 [ICamIpcInternalRectangleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingProtectedCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddMovement"></a> AddMovement\(\)

```csharp
ICamIpcProbingModelItem AddMovement()
```

#### Returns

 [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddNcActionItem"></a> AddNcActionItem\(\)

```csharp
ICamIpcNcActionProbingCycle AddNcActionItem()
```

#### Returns

 [ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddSurfaceCycle"></a> AddSurfaceCycle\(\)

```csharp
ICamIpcSurfaceProbingCycle AddSurfaceCycle()
```

#### Returns

 [ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddThreePointsWebCycle"></a> AddThreePointsWebCycle\(\)

```csharp
ICamIpcThreePointsWebProbingCycle AddThreePointsWebCycle()
```

#### Returns

 [ICamIpcThreePointsWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcThreePointsWebProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddTripleWallExternalCornerCycle"></a> AddTripleWallExternalCornerCycle\(\)

```csharp
ICamIpcTripleWallExternalCornerCycle AddTripleWallExternalCornerCycle()
```

#### Returns

 [ICamIpcTripleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallExternalCornerCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddTripleWallInternalCornerCycle"></a> AddTripleWallInternalCornerCycle\(\)

```csharp
ICamIpcTripleWallInternalCornerCycle AddTripleWallInternalCornerCycle()
```

#### Returns

 [ICamIpcTripleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallInternalCornerCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_AddWebCycle"></a> AddWebCycle\(\)

```csharp
ICamIpcWebProbingCycle AddWebCycle()
```

#### Returns

 [ICamIpcWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcWebProbingCycle.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_DeleteItem_CAMIPC_ModelFormerTypes_ICamIpcProbingModelItem_"></a> DeleteItem\(ICamIpcProbingModelItem\)

```csharp
void DeleteItem(ICamIpcProbingModelItem Item)
```

#### Parameters

`Item` [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_GetItems"></a> GetItems\(\)

```csharp
ICamIpcProbingModelItemIterator GetItems()
```

#### Returns

 [ICamIpcProbingModelItemIterator](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItemIterator.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_GetSelectedItem"></a> GetSelectedItem\(\)

```csharp
ICamIpcProbingModelItem GetSelectedItem()
```

#### Returns

 [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems_GetTemplateLibrary_System_Int32_"></a> GetTemplateLibrary\(int\)

```csharp
ICamIpcProbingTemplateLibrary GetTemplateLibrary(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md)

