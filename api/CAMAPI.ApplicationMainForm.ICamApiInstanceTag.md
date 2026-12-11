# <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag"></a> Interface ICamApiInstanceTag

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("33A69FC8-D6A5-4C95-B294-4C7A91DF9F79")]
public interface ICamApiInstanceTag
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_AutoColor"></a> AutoColor

```csharp
bool AutoColor { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_OwnerProcessId"></a> OwnerProcessId

```csharp
int OwnerProcessId { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_Text"></a> Text

```csharp
string Text { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiInstanceTag_SetOwnerProcessId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetOwnerProcessId\(int, out TResultStatus\)

```csharp
void SetOwnerProcessId(int ProcessId, out TResultStatus ResultStatus)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

