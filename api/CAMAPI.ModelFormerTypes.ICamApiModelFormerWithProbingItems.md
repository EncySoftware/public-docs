# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems"></a> Interface ICamApiModelFormerWithProbingItems

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("DFFF1A12-5DD9-48FE-A0DB-DC8687827B46")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormerWithProbingItems
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_TemplateLibraryCount"></a> TemplateLibraryCount

```csharp
int TemplateLibraryCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddBossCycle"></a> AddBossCycle\(\)

```csharp
ICamApiBossProbingCycle AddBossCycle()
```

#### Returns

 [ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddCycleByTemplate_System_String_"></a> AddCycleByTemplate\(string\)

```csharp
ICamApiProbingModelItem AddCycleByTemplate(string TemplateFileName)
```

#### Parameters

`TemplateFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddDoubleWallExternalCornerCycle"></a> AddDoubleWallExternalCornerCycle\(\)

```csharp
ICamApiDoubleWallExternalCornerCycle AddDoubleWallExternalCornerCycle()
```

#### Returns

 [ICamApiDoubleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallExternalCornerCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddDoubleWallInternalCornerCycle"></a> AddDoubleWallInternalCornerCycle\(\)

```csharp
ICamApiDoubleWallInternalCornerCycle AddDoubleWallInternalCornerCycle()
```

#### Returns

 [ICamApiDoubleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallInternalCornerCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddExternalRectangleCycle"></a> AddExternalRectangleCycle\(\)

```csharp
ICamApiExternalRectangleProbingCycle AddExternalRectangleCycle()
```

#### Returns

 [ICamApiExternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiExternalRectangleProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddFrameOutputCycle"></a> AddFrameOutputCycle\(\)

```csharp
ICamApiFrameOutputProbingCycle AddFrameOutputCycle()
```

#### Returns

 [ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddGrooveCycle"></a> AddGrooveCycle\(\)

```csharp
ICamApiGrooveProbingCycle AddGrooveCycle()
```

#### Returns

 [ICamApiGrooveProbingCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddGrooveProtectedCycle"></a> AddGrooveProtectedCycle\(\)

```csharp
ICamApiGrooveProbingProtectedCycle AddGrooveProtectedCycle()
```

#### Returns

 [ICamApiGrooveProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingProtectedCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddGroup"></a> AddGroup\(\)

```csharp
ICamApiProbingModelItem AddGroup()
```

#### Returns

 [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddHoleCycle"></a> AddHoleCycle\(\)

```csharp
ICamApiHoleProbingCycle AddHoleCycle()
```

#### Returns

 [ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddHoleProtectedCycle"></a> AddHoleProtectedCycle\(\)

```csharp
ICamApiHoleProbingProtectedCycle AddHoleProtectedCycle()
```

#### Returns

 [ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddInternalRectangleCycle"></a> AddInternalRectangleCycle\(\)

```csharp
ICamApiInternalRectangleProbingCycle AddInternalRectangleCycle()
```

#### Returns

 [ICamApiInternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddInternalRectangleProtectedCycle"></a> AddInternalRectangleProtectedCycle\(\)

```csharp
ICamApiInternalRectangleProbingProtectedCycle AddInternalRectangleProtectedCycle()
```

#### Returns

 [ICamApiInternalRectangleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingProtectedCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddMovement"></a> AddMovement\(\)

```csharp
ICamApiProbingModelItem AddMovement()
```

#### Returns

 [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddNcActionItem"></a> AddNcActionItem\(\)

```csharp
ICamApiNcActionProbingCycle AddNcActionItem()
```

#### Returns

 [ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddSurfaceCycle"></a> AddSurfaceCycle\(\)

```csharp
ICamApiSurfaceProbingCycle AddSurfaceCycle()
```

#### Returns

 [ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddThreePointsWebCycle"></a> AddThreePointsWebCycle\(\)

```csharp
ICamApiThreePointsWebProbingCycle AddThreePointsWebCycle()
```

#### Returns

 [ICamApiThreePointsWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiThreePointsWebProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddTripleWallExternalCornerCycle"></a> AddTripleWallExternalCornerCycle\(\)

```csharp
ICamApiTripleWallExternalCornerCycle AddTripleWallExternalCornerCycle()
```

#### Returns

 [ICamApiTripleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallExternalCornerCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddTripleWallInternalCornerCycle"></a> AddTripleWallInternalCornerCycle\(\)

```csharp
ICamApiTripleWallInternalCornerCycle AddTripleWallInternalCornerCycle()
```

#### Returns

 [ICamApiTripleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallInternalCornerCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_AddWebCycle"></a> AddWebCycle\(\)

```csharp
ICamApiWebProbingCycle AddWebCycle()
```

#### Returns

 [ICamApiWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiWebProbingCycle.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_DeleteItem_CAMAPI_ModelFormerTypes_ICamApiProbingModelItem_"></a> DeleteItem\(ICamApiProbingModelItem\)

```csharp
void DeleteItem(ICamApiProbingModelItem Item)
```

#### Parameters

`Item` [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_GetItems"></a> GetItems\(\)

```csharp
ICamApiProbingModelItemIterator GetItems()
```

#### Returns

 [ICamApiProbingModelItemIterator](CAMAPI.ModelFormerTypes.ICamApiProbingModelItemIterator.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_GetSelectedItem"></a> GetSelectedItem\(\)

```csharp
ICamApiProbingModelItem GetSelectedItem()
```

#### Returns

 [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems_GetTemplateLibrary_System_Int32_"></a> GetTemplateLibrary\(int\)

```csharp
ICamApiProbingTemplateLibrary GetTemplateLibrary(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md)

