# <a id="CADAPI_Feature_ICadApiFeature"></a> Interface ICadApiFeature

Namespace: [CADAPI.Feature](CADAPI.Feature.md)  
Assembly: CADAPI.Feature.dll  

```csharp
[Guid("4A3C1D2E-7B8F-4E02-9C11-6A5FBE8D4017")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadApiFeature
```

## Properties

### <a id="CADAPI_Feature_ICadApiFeature_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Feature_ICadApiFeature_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Feature_ICadApiFeature_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_Feature_ICadApiFeature_IsValid"></a> IsValid

```csharp
bool IsValid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADAPI_Feature_ICadApiFeature_TypeId"></a> TypeId

```csharp
string TypeId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CADAPI_Feature_ICadApiFeature_Face_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Face\(int, out TResultStatus\)

```csharp
ICadApiFace Face(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiFace](CADAPI.Body.ICadApiFace.md)

