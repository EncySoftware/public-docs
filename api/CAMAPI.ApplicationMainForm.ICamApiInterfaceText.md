# <a id="CAMAPI_ApplicationMainForm_ICamApiInterfaceText"></a> Interface ICamApiInterfaceText

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A1F3E614-6BEB-4D39-80F3-FA2C1AC59164")]
public interface ICamApiInterfaceText
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiInterfaceText_Keys"></a> Keys

```csharp
IListString Keys { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiInterfaceText_Text"></a> Text

```csharp
string Text { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiInterfaceText_SetText_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetText\(string, string, out TResultStatus\)

```csharp
void SetText(string Key, string Value, out TResultStatus ResultStatus)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

