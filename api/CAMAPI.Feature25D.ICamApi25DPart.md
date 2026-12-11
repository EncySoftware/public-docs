# <a id="CAMAPI_Feature25D_ICamApi25DPart"></a> Interface ICamApi25DPart

Namespace: [CAMAPI.Feature25D](CAMAPI.Feature25D.md)  
Assembly: CAMAPI.Feature25D.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2B480F3B-45B4-4D85-959B-10E58D184E63")]
public interface ICamApi25DPart
```

## Properties

### <a id="CAMAPI_Feature25D_ICamApi25DPart_DrawingNode"></a> DrawingNode

```csharp
string DrawingNode { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_IsAnalyzed"></a> IsAnalyzed

```csharp
bool IsAnalyzed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_PlaneId"></a> PlaneId

```csharp
long PlaneId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_Pmi_System_Int32_"></a> Pmi\[int\]

```csharp
ICamApi25DPmiBinding Pmi[int Index] { get; }
```

#### Property Value

 [ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_PmiCount"></a> PmiCount

```csharp
int PmiCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_Size"></a> Size

```csharp
TST3DPoint Size { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_TextUnits"></a> TextUnits

```csharp
TCamApiPmiWrittenUnits TextUnits { get; }
```

#### Property Value

 [TCamApiPmiWrittenUnits](CAMAPI.Pmi.TCamApiPmiWrittenUnits.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPart_Thickness"></a> Thickness

```csharp
double Thickness { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

