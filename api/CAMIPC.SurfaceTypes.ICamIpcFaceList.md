# <a id="CAMIPC_SurfaceTypes_ICamIpcFaceList"></a> Interface ICamIpcFaceList

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D6BC9398-1EBC-4C76-9D9F-039CE1837F27")]
public interface ICamIpcFaceList
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceList_Face_System_Int32_"></a> Face\[int\]

```csharp
ICamIpcFace Face[int i] { get; }
```

#### Property Value

 [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceList_GetMesh_System_Int32_System_Double_System_Double_System_Boolean_"></a> GetMesh\(int, double, double, bool\)

```csharp
ICamIpcMesh GetMesh(int i, double Tol, double HoleCappingSize, bool FromThread)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HoleCappingSize` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FromThread` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamIpcMesh](CAMIPC.MeshTypes.ICamIpcMesh.md)

