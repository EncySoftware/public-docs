# <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper"></a> Class FacesToTriangulatedFilesConverterHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)

```csharp
public static class FacesToTriangulatedFilesConverterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FacesToTriangulatedFilesConverterHelper](CAMAPI.DotnetHelper.FacesToTriangulatedFilesConverterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__"></a> Color\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>\)

Color for converter

```csharp
public static int Color(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_SaveFacesToOSD_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_String_"></a> SaveFacesToOSD\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>, ComWrapper<ICamApiFaceList\>, string\)

Save faces to OSD file

```csharp
public static void SaveFacesToOSD(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom, ComWrapper<ICamApiFaceList> faceListCom, string modelPath)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

`faceListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`modelPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_SaveFacesToSTL_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_String_"></a> SaveFacesToSTL\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>, ComWrapper<ICamApiFaceList\>, string\)

Save faces to STL file

```csharp
public static void SaveFacesToSTL(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom, ComWrapper<ICamApiFaceList> faceListCom, string modelPath)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

`faceListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`modelPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__System_Int32_"></a> SetColor\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>, int\)

Color for converter

```csharp
public static void SetColor(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom, int color)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

`color` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__System_Double_"></a> SetTolerance\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>, double\)

Tolerance for converter

```csharp
public static void SetTolerance(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom, double tolerance)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FacesToTriangulatedFilesConverterHelper_Tolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter__"></a> Tolerance\(ComWrapper<ICamApiFacesToTriangulatedFilesConverter\>\)

Tolerance for converter

```csharp
public static double Tolerance(this ComWrapper<ICamApiFacesToTriangulatedFilesConverter> converterCom)
```

#### Parameters

`converterCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFacesToTriangulatedFilesConverter](CAMAPI.GeomModel.ICamApiFacesToTriangulatedFilesConverter.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

