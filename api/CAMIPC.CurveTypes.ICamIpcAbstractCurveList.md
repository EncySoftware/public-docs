# <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveList"></a> Interface ICamIpcAbstractCurveList

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[Guid("8B9F7E88-DD41-4AF2-AB53-A7801EAC3194")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcAbstractCurveList
```

## Properties

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveList_Curve_System_Int32_"></a> Curve\[int\]

```csharp
ICamIpcAbstractCurve Curve[int i] { get; }
```

#### Property Value

 [ICamIpcAbstractCurve](CAMIPC.CurveTypes.ICamIpcAbstractCurve.md)

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

