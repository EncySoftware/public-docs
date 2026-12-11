# <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding"></a> Interface ICamApi25DPmiBinding

Namespace: [CAMAPI.Feature25D](CAMAPI.Feature25D.md)  
Assembly: CAMAPI.Feature25D.dll  

```csharp
[Guid("DD544934-39ED-4AF7-A3E2-38E86C154D8C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApi25DPmiBinding
```

## Properties

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_BindMethod"></a> BindMethod

```csharp
TCamApi25DBindMethod BindMethod { get; }
```

#### Property Value

 [TCamApi25DBindMethod](CAMAPI.Feature25D.TCamApi25DBindMethod.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_Confidence"></a> Confidence

```csharp
double Confidence { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_Note"></a> Note

```csharp
string Note { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_Parameter"></a> Parameter

```csharp
TCamApi25DPmiParameter Parameter { get; }
```

#### Property Value

 [TCamApi25DPmiParameter](CAMAPI.Feature25D.TCamApi25DPmiParameter.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_ParameterIndex"></a> ParameterIndex

```csharp
int ParameterIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_Pmi"></a> Pmi

```csharp
ICamApiPmi Pmi { get; }
```

#### Property Value

 [ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_Role"></a> Role

```csharp
TCamApi25DPmiRole Role { get; }
```

#### Property Value

 [TCamApi25DPmiRole](CAMAPI.Feature25D.TCamApi25DPmiRole.md)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_SourceObjectId"></a> SourceObjectId

```csharp
long SourceObjectId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_Feature25D_ICamApi25DPmiBinding_TitleBlockField"></a> TitleBlockField

```csharp
string TitleBlockField { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

