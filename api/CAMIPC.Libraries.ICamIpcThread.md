# <a id="CAMIPC_Libraries_ICamIpcThread"></a> Interface ICamIpcThread

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[Guid("F3D90496-32BD-4E16-A911-D4DF5B59A8E6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcThread
```

## Properties

### <a id="CAMIPC_Libraries_ICamIpcThread_HoleDiameter"></a> HoleDiameter

```csharp
double HoleDiameter { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_InclinationAngle"></a> InclinationAngle

```csharp
double InclinationAngle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_InnerDiameter"></a> InnerDiameter

```csharp
double InnerDiameter { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcThread_NominalDiameter"></a> NominalDiameter

```csharp
double NominalDiameter { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_Orientation"></a> Orientation

```csharp
TCamApiThreadOrientation Orientation { get; }
```

#### Property Value

 [TCamApiThreadOrientation](CAMAPI.Libraries.TCamApiThreadOrientation.md)

### <a id="CAMIPC_Libraries_ICamIpcThread_OuterDiameter"></a> OuterDiameter

```csharp
double OuterDiameter { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_Pitch"></a> Pitch

```csharp
double Pitch { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_PitchKind"></a> PitchKind

```csharp
TCamApiThreadPitchKind PitchKind { get; }
```

#### Property Value

 [TCamApiThreadPitchKind](CAMAPI.Libraries.TCamApiThreadPitchKind.md)

### <a id="CAMIPC_Libraries_ICamIpcThread_ProfileAngle"></a> ProfileAngle

```csharp
double ProfileAngle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_StartCount"></a> StartCount

```csharp
int StartCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Libraries_ICamIpcThread_TaperAngle"></a> TaperAngle

```csharp
double TaperAngle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Libraries_ICamIpcThread_ThreadType"></a> ThreadType

```csharp
TCamApiThreadType ThreadType { get; }
```

#### Property Value

 [TCamApiThreadType](CAMAPI.Libraries.TCamApiThreadType.md)

### <a id="CAMIPC_Libraries_ICamIpcThread_ThreadsPerInch"></a> ThreadsPerInch

```csharp
double ThreadsPerInch { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_Libraries_ICamIpcThread_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

