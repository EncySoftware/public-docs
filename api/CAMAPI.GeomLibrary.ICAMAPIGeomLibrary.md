# <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary"></a> Interface ICAMAPIGeomLibrary

Namespace: [CAMAPI.GeomLibrary](CAMAPI.GeomLibrary.md)  
Assembly: CAMAPI.GeomLibrary.dll  

```csharp
[Guid("9C459287-08B0-4130-8CF8-7EEF69ED9EEE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIGeomLibrary
```

## Properties

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_HideUserMessages"></a> HideUserMessages

```csharp
bool HideUserMessages { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_SearchFontFolder"></a> SearchFontFolder

```csharp
string SearchFontFolder { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_VisTolerancePercent"></a> VisTolerancePercent

```csharp
int VisTolerancePercent { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_CreateFacesToTriangulatedFilesConverter"></a> CreateFacesToTriangulatedFilesConverter\(\)

```csharp
ICamApiFacesToTriangulatedFilesConverter CreateFacesToTriangulatedFilesConverter()
```

#### Returns

 [ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_CreateGeometryImporter_CAMAPI_ResultStatus_TResultStatus__"></a> CreateGeometryImporter\(out TResultStatus\)

```csharp
ICAMAPIGeometryImporter CreateGeometryImporter(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_CreateGeometryModel_CAMAPI_ResultStatus_TResultStatus__"></a> CreateGeometryModel\(out TResultStatus\)

```csharp
ICAMAPIGeometryModel CreateGeometryModel(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_CreateProjectEtalonFormer_CAMAPI_ResultStatus_TResultStatus__"></a> CreateProjectEtalonFormer\(out TResultStatus\)

```csharp
ICAMAPIProjectEtalonFormer CreateProjectEtalonFormer(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIProjectEtalonFormer](CAMAPI.EtalonProject.ICAMAPIProjectEtalonFormer.md)

### <a id="CAMAPI_GeomLibrary_ICAMAPIGeomLibrary_CreateTurnGeneratrixExtractor"></a> CreateTurnGeneratrixExtractor\(\)

```csharp
ICMAPITurnGeneratrixExtractor CreateTurnGeneratrixExtractor()
```

#### Returns

 [ICMAPITurnGeneratrixExtractor](CAMAPI.GeomModel.ICMAPITurnGeneratrixExtractor.md)

