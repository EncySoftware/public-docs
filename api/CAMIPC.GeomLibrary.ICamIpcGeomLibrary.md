# <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary"></a> Interface ICamIpcGeomLibrary

Namespace: [CAMIPC.GeomLibrary](CAMIPC.GeomLibrary.md)  
Assembly: CAMIPC.GeomLibrary.dll  

```csharp
[Guid("96104C09-D664-46B4-9074-AA7BB6276EDA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGeomLibrary
```

## Properties

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_HideUserMessages"></a> HideUserMessages

```csharp
bool HideUserMessages { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_SearchFontFolder"></a> SearchFontFolder

```csharp
string SearchFontFolder { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_VisTolerancePercent"></a> VisTolerancePercent

```csharp
int VisTolerancePercent { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_CreateGeometryImporter_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateGeometryImporter\(ref TExecuteContext\)

```csharp
ICamIpcGeometryImporter CreateGeometryImporter(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_CreateGeometryModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateGeometryModel\(ref TExecuteContext\)

```csharp
ICamIpcGeometryModel CreateGeometryModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_CreateTurnGeneratrixExtractor"></a> CreateTurnGeneratrixExtractor\(\)

```csharp
ICamIpcTurnGeneratrixExtractor CreateTurnGeneratrixExtractor()
```

#### Returns

 [ICamIpcTurnGeneratrixExtractor](CAMIPC.GeomModel.ICamIpcTurnGeneratrixExtractor.md)

### <a id="CAMIPC_GeomLibrary_ICamIpcGeomLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

