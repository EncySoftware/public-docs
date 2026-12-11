# <a id="CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList"></a> Interface ICamApiEdgeFaceInfoList

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8AA4E535-2742-4B96-BA5D-7F9C1C2B5983")]
public interface ICamApiEdgeFaceInfoList
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamApiEdgeFaceInfo Item[int i] { get; }
```

#### Property Value

 [ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList_GetByEdge_CAMAPI_SurfaceTypes_ICamApiEdge_"></a> GetByEdge\(ICamApiEdge\)

```csharp
ICamApiEdgeFaceInfo GetByEdge(ICamApiEdge Edge)
```

#### Parameters

`Edge` [ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)

#### Returns

 [ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)

