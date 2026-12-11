# <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo"></a> Interface ICamIpcEdgeFaceInfo

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("1C9F3D2A-6B0E-4A51-9F77-2C8D5E0A4B31")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcEdgeFaceInfo
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_FaceA"></a> FaceA

```csharp
ICamIpcFace FaceA { get; }
```

#### Property Value

 [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_FaceB"></a> FaceB

```csharp
ICamIpcFace FaceB { get; }
```

#### Property Value

 [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_IsBoundary"></a> IsBoundary

```csharp
bool IsBoundary { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_IsConcave"></a> IsConcave

```csharp
bool IsConcave { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_IsConvex"></a> IsConvex

```csharp
bool IsConvex { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_IsSmooth"></a> IsSmooth

```csharp
bool IsSmooth { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

