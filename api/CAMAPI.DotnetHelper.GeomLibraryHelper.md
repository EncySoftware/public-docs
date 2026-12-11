# <a id="CAMAPI_DotnetHelper_GeomLibraryHelper"></a> Class GeomLibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)

```csharp
public static class GeomLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeomLibraryHelper](CAMAPI.DotnetHelper.GeomLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_CreateGeometryImporter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> CreateGeometryImporter\(ComWrapper<ICAMAPIGeomLibrary\>\)

Create geometry importer

```csharp
public static ComWrapper<ICAMAPIGeometryImporter> CreateGeometryImporter(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_CreateGeometryModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> CreateGeometryModel\(ComWrapper<ICAMAPIGeomLibrary\>\)

Create geometry model

```csharp
public static ComWrapper<ICAMAPIGeometryModel> CreateGeometryModel(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_CreateProjectEtalonFormer_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> CreateProjectEtalonFormer\(ComWrapper<ICAMAPIGeomLibrary\>\)

Create project etalon former

```csharp
public static ComWrapper<ICAMAPIProjectEtalonFormer> CreateProjectEtalonFormer(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIProjectEtalonFormer](CAMAPI.EtalonProject.ICAMAPIProjectEtalonFormer.md)\>

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_CreateTurnGeneratrixExtractor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> CreateTurnGeneratrixExtractor\(ComWrapper<ICAMAPIGeomLibrary\>\)

Create generatrix extractor

```csharp
public static ComWrapper<ICMAPITurnGeneratrixExtractor> CreateTurnGeneratrixExtractor(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICMAPITurnGeneratrixExtractor](CAMAPI.GeomModel.ICMAPITurnGeneratrixExtractor.md)\>

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_HideUserMessages_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> HideUserMessages\(ComWrapper<ICAMAPIGeomLibrary\>\)

Do not show user messages

```csharp
public static bool HideUserMessages(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_SearchFontFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> SearchFontFolder\(ComWrapper<ICAMAPIGeomLibrary\>\)

The priority place to find font files when passing tests on a virtual machine

```csharp
public static string SearchFontFolder(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_SetHideUserMessages_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__System_Boolean_"></a> SetHideUserMessages\(ComWrapper<ICAMAPIGeomLibrary\>, bool\)

Set whether user messages should be hidden

```csharp
public static void SetHideUserMessages(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom, bool value)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_SetSearchFontFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__System_String_"></a> SetSearchFontFolder\(ComWrapper<ICAMAPIGeomLibrary\>, string\)

Set the priority place to find font files when passing tests on a virtual machine

```csharp
public static void SetSearchFontFolder(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom, string value)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_SetVisTolerancePercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__System_Int32_"></a> SetVisTolerancePercent\(ComWrapper<ICAMAPIGeomLibrary\>, int\)

Set percentage of visualization accuracy (0-100)

```csharp
public static void SetVisTolerancePercent(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom, int value)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeomLibraryHelper_VisTolerancePercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomLibrary_ICAMAPIGeomLibrary__"></a> VisTolerancePercent\(ComWrapper<ICAMAPIGeomLibrary\>\)

Percentage of visualization accuracy (0-100)

```csharp
public static int VisTolerancePercent(this ComWrapper<ICAMAPIGeomLibrary> geomLibCom)
```

#### Parameters

`geomLibCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeomLibrary](CAMAPI.GeomLibrary.ICAMAPIGeomLibrary.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

