# <a id="CAMAPI_SurfaceTypes_ICamApiFaceList"></a> Interface ICamApiFaceList

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[Guid("E981B94D-5301-4B7A-A413-AD0C830084BB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFaceList
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiFaceList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiFaceList_Face_System_Int32_"></a> Face\[int\]

```csharp
ICamApiFace Face[int i] { get; }
```

#### Property Value

 [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiFaceList_GetMesh_System_Int32_System_Double_System_Double_System_Boolean_"></a> GetMesh\(int, double, double, bool\)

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

