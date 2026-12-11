# <a id="CAMAPI_Technologist_ICamApiOperationCatalogList"></a> Interface ICamApiOperationCatalogList

Namespace: [CAMAPI.Technologist](CAMAPI.Technologist.md)  
Assembly: CAMAPI.Technologist.dll  

```csharp
[Guid("B1E6C4A0-2D7F-4A11-9C33-0A1B2C3D4E06")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiOperationCatalogList
```

## Properties

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_Catalog_System_Int32_"></a> Catalog\[int\]

```csharp
ICamApiOperationCatalog Catalog[int Index] { get; }
```

#### Property Value

 [ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_BeginUpdate"></a> BeginUpdate\(\)

```csharp
void BeginUpdate()
```

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_CreateCatalog_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateCatalog\(string, out TResultStatus\)

```csharp
ICamApiOperationCatalog CreateCatalog(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_DeleteCatalog_CAMAPI_Technologist_ICamApiOperationCatalog_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteCatalog\(ICamApiOperationCatalog, out TResultStatus\)

```csharp
void DeleteCatalog(ICamApiOperationCatalog Catalog, out TResultStatus ResultStatus)
```

#### Parameters

`Catalog` [ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_EndUpdate_CAMAPI_ResultStatus_TResultStatus__"></a> EndUpdate\(out TResultStatus\)

```csharp
void EndUpdate(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_Export_CAMAPI_Technologist_ICamApiOperationCatalog_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Export\(ICamApiOperationCatalog, string, out TResultStatus\)

```csharp
void Export(ICamApiOperationCatalog Catalog, string FilePath, out TResultStatus ResultStatus)
```

#### Parameters

`Catalog` [ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalogList_Import_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Import\(string, out TResultStatus\)

```csharp
void Import(string FilePath, out TResultStatus ResultStatus)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

