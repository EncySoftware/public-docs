# <a id="CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter"></a> Interface ICamApiFacesToTriangulatedFilesConverter

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A5D81DDA-E754-4020-97C5-046E6984B098")]
public interface ICamApiFacesToTriangulatedFilesConverter
```

## Properties

### <a id="CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter_Tolerance"></a> Tolerance

```csharp
double Tolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter_SaveFacesToOSD_CAMAPI_SurfaceTypes_ICamApiFaceList_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveFacesToOSD\(ICamApiFaceList, string, out TResultStatus\)

```csharp
void SaveFacesToOSD(ICamApiFaceList faces, string FileName, out TResultStatus ret)
```

#### Parameters

`faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiFacesToTriangulatedFilesConverter_SaveFacesToSTL_CAMAPI_SurfaceTypes_ICamApiFaceList_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveFacesToSTL\(ICamApiFaceList, string, out TResultStatus\)

```csharp
void SaveFacesToSTL(ICamApiFaceList faces, string FileName, out TResultStatus ret)
```

#### Parameters

`faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

