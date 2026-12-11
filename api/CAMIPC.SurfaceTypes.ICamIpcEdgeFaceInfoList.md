# <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList"></a> Interface ICamIpcEdgeFaceInfoList

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("2D7A6C14-9E35-4B82-A1F0-7B3C9D5E6A02")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcEdgeFaceInfoList
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamIpcEdgeFaceInfo Item[int i] { get; }
```

#### Property Value

 [ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList_GetByEdge_CAMIPC_SurfaceTypes_ICamIpcEdge_"></a> GetByEdge\(ICamIpcEdge\)

```csharp
ICamIpcEdgeFaceInfo GetByEdge(ICamIpcEdge Edge)
```

#### Parameters

`Edge` [ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)

#### Returns

 [ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

