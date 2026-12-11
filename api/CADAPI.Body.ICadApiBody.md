# <a id="CADAPI_Body_ICadApiBody"></a> Interface ICadApiBody

Namespace: [CADAPI.Body](CADAPI.Body.md)  
Assembly: CADAPI.Body.dll  

```csharp
[Guid("8C0FA9E2-7A6E-4E9B-9D3F-2D5E8C1A4B70")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadApiBody
```

## Properties

### <a id="CADAPI_Body_ICadApiBody_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Body_ICadApiBody_EdgeCount"></a> EdgeCount

```csharp
int EdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Body_ICadApiBody_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Body_ICadApiBody_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Body_ICadApiBody_IsSolid"></a> IsSolid

```csharp
bool IsSolid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CADAPI_Body_ICadApiBody_EdgeId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> EdgeId\(int, out TResultStatus\)

```csharp
string EdgeId(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Body_ICadApiBody_FaceId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> FaceId\(int, out TResultStatus\)

```csharp
string FaceId(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Body_ICadApiBody_GetBoxMax_System_Double__System_Double__System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetBoxMax\(out double, out double, out double, out TResultStatus\)

```csharp
void GetBoxMax(out double X, out double Y, out double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Body_ICadApiBody_GetBoxMin_System_Double__System_Double__System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetBoxMin\(out double, out double, out double, out TResultStatus\)

```csharp
void GetBoxMin(out double X, out double Y, out double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

