# <a id="CAMAPI_SimulationScene_ICamApiSimulationScenePolyline"></a> Interface ICamApiSimulationScenePolyline

Namespace: [CAMAPI.SimulationScene](CAMAPI.SimulationScene.md)  
Assembly: CAMAPI.SimulationScene.dll  

```csharp
[Guid("22C932FC-0082-4585-9DCA-425C03782FE9")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSimulationScenePolyline
```

## Properties

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScenePolyline_PointCount"></a> PointCount

```csharp
int PointCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScenePolyline_CopyPoints_System_Int32_System_IntPtr_System_Int32_"></a> CopyPoints\(int, nint, int\)

```csharp
int CopyPoints(int First, nint Coords, int CoordCapacity)
```

#### Parameters

`First` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScenePolyline_CopyRapidFlags_System_Int32_System_IntPtr_System_Int32_"></a> CopyRapidFlags\(int, nint, int\)

```csharp
int CopyRapidFlags(int First, nint Flags, int FlagCapacity)
```

#### Parameters

`First` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Flags` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`FlagCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

