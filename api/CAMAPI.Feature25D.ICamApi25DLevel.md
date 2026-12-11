# <a id="CAMAPI_Feature25D_ICamApi25DLevel"></a> Interface ICamApi25DLevel

Namespace: [CAMAPI.Feature25D](CAMAPI.Feature25D.md)  
Assembly: CAMAPI.Feature25D.dll  

```csharp
[Guid("45960236-3B5A-4FEA-AAED-98AB3EF30269")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApi25DLevel
```

## Properties

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_Height"></a> Height

```csharp
double Height { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_IsAmbiguous"></a> IsAmbiguous

```csharp
bool IsAmbiguous { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_IsKnown"></a> IsKnown

```csharp
bool IsKnown { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_Island_System_Int32_"></a> Island\[int\]

```csharp
ICamApi25DLoop Island[int Index] { get; }
```

#### Property Value

 [ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_IslandCount"></a> IslandCount

```csharp
int IslandCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_Offset"></a> Offset

```csharp
double Offset { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_Outer"></a> Outer

```csharp
ICamApi25DLoop Outer { get; }
```

#### Property Value

 [ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_Reference"></a> Reference

```csharp
TCamApi25DLevelReference Reference { get; }
```

#### Property Value

 [TCamApi25DLevelReference](CAMAPI.Feature25D.TCamApi25DLevelReference.md)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_ReferenceFeatureId"></a> ReferenceFeatureId

```csharp
string ReferenceFeatureId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Feature25D_ICamApi25DLevel_ReferenceLevel"></a> ReferenceLevel

```csharp
int ReferenceLevel { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

