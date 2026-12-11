# <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder"></a> Interface ICamApiFaceListBuilder

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[Guid("96356E13-FF8B-4BB3-8D39-9CB6D13B3EDF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFaceListBuilder : ICamApiFaceList
```

#### Implements

[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

## Properties

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_Face_System_Int32_"></a> Face\[int\]

```csharp
ICamApiFace Face[int i] { get; }
```

#### Property Value

 [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_Add_CAMAPI_SurfaceTypes_ICamApiFace_"></a> Add\(ICamApiFace\)

```csharp
void Add(ICamApiFace Face)
```

#### Parameters

`Face` [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_AddFace_CAMAPI_SurfaceTypes_ICamApiFace_CAMAPI_ResultStatus_TResultStatus__"></a> AddFace\(ICamApiFace, out TResultStatus\)

```csharp
void AddFace(ICamApiFace Face, out TResultStatus ResultStatus)
```

#### Parameters

`Face` [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_AddRange_CAMAPI_SurfaceTypes_ICamApiFaceList_"></a> AddRange\(ICamApiFaceList\)

```csharp
void AddRange(ICamApiFaceList Faces)
```

#### Parameters

`Faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_Build"></a> Build\(\)

```csharp
ICamApiFaceList Build()
```

#### Returns

 [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

### <a id="CAMAPI_TechSolvers_ICamApiFaceListBuilder_GetMesh_System_Int32_System_Double_System_Double_System_Boolean_"></a> GetMesh\(int, double, double, bool\)

```csharp
ICamApiMesh GetMesh(int i, double Tol, double HoleCappingSize, bool FromThread)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HoleCappingSize` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FromThread` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)

