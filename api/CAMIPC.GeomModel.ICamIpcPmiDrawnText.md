# <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText"></a> Interface ICamIpcPmiDrawnText

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("808DA3B8-FAEA-48F6-A637-324B8B194C13")]
public interface ICamIpcPmiDrawnText
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_Angle"></a> Angle

```csharp
double Angle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_Height"></a> Height

```csharp
double Height { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_Lines"></a> Lines

```csharp
string Lines { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_Position"></a> Position

```csharp
TST3DPoint Position { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_Role"></a> Role

```csharp
TCamApiPmiTextRole Role { get; }
```

#### Property Value

 [TCamApiPmiTextRole](CAMAPI.GeomModel.TCamApiPmiTextRole.md)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcPmiDrawnText_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

