# <a id="CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem"></a> Interface ICamIpcProjectCurveModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("46DB54AC-50EF-4EF9-B4E9-864F0E41802B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcProjectCurveModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem_Compensated"></a> Compensated

```csharp
bool Compensated { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem_Is5DCurve"></a> Is5DCurve

```csharp
bool Is5DCurve { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem_ProjectMethod"></a> ProjectMethod

```csharp
TModelFormerProjectMethod ProjectMethod { get; set; }
```

#### Property Value

 [TModelFormerProjectMethod](CAMIPC.ModelFormerTypes.TModelFormerProjectMethod.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

