# <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder"></a> Interface ICamIpcFaceListBuilder

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("46596A0A-FE47-44FC-AAC8-0FA899ECDA74")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFaceListBuilder
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder_Face_System_Int32_"></a> Face\[int\]

```csharp
ICamIpcFace Face[int i] { get; }
```

#### Property Value

 [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder_Add_CAMIPC_SurfaceTypes_ICamIpcFace_"></a> Add\(ICamIpcFace\)

```csharp
void Add(ICamIpcFace Face)
```

#### Parameters

`Face` [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder_Build"></a> Build\(\)

```csharp
ICamIpcFaceList Build()
```

#### Returns

 [ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

