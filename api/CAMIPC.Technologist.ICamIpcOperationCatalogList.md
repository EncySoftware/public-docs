# <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList"></a> Interface ICamIpcOperationCatalogList

Namespace: [CAMIPC.Technologist](CAMIPC.Technologist.md)  
Assembly: CAMIPC.Technologist.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A2F7D310-2C1B-4D3E-9A6F-2B7C8D9E0B14")]
public interface ICamIpcOperationCatalogList
```

## Properties

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_Catalog_System_Int32_"></a> Catalog\[int\]

```csharp
ICamIpcOperationCatalog Catalog[int Index] { get; }
```

#### Property Value

 [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_BeginUpdate_CAMIPC_ExecuteContext_TExecuteContext__"></a> BeginUpdate\(ref TExecuteContext\)

```csharp
void BeginUpdate(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_CreateCatalog_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateCatalog\(string, ref TExecuteContext\)

```csharp
ICamIpcOperationCatalog CreateCatalog(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_DeleteCatalog_CAMIPC_Technologist_ICamIpcOperationCatalog_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteCatalog\(ICamIpcOperationCatalog, ref TExecuteContext\)

```csharp
void DeleteCatalog(ICamIpcOperationCatalog Catalog, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Catalog` [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_EndUpdate_CAMIPC_ExecuteContext_TExecuteContext__"></a> EndUpdate\(ref TExecuteContext\)

```csharp
void EndUpdate(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_Export_CAMIPC_Technologist_ICamIpcOperationCatalog_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Export\(ICamIpcOperationCatalog, string, ref TExecuteContext\)

```csharp
void Export(ICamIpcOperationCatalog Catalog, string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Catalog` [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalogList_Import_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Import\(string, ref TExecuteContext\)

```csharp
void Import(string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

