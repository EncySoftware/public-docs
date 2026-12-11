# <a id="CAMIPC_SurfaceTypes_ICamIpcEdge"></a> Interface ICamIpcEdge

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("773A8BA1-F845-422A-B8D0-E94C76636BCF")]
public interface ICamIpcEdge
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdge_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdge_Length"></a> Length

```csharp
double Length { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdge_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdge_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

