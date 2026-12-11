# <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator"></a> Interface ICamApiProgressIndicator

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B4F28D17-6C39-4E0A-8B52-1D9A7C4F3E08")]
public interface ICamApiProgressIndicator
```

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_GetCaption"></a> GetCaption\(\)

```csharp
string GetCaption()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_GetPercent"></a> GetPercent\(\)

```csharp
int GetPercent()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_Hide_CAMAPI_ResultStatus_TResultStatus__"></a> Hide\(out TResultStatus\)

```csharp
void Hide(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_SetCaption_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetCaption\(string, out TResultStatus\)

```csharp
void SetCaption(string Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_SetPercent_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetPercent\(int, out TResultStatus\)

```csharp
void SetPercent(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_Show_CAMAPI_ResultStatus_TResultStatus__"></a> Show\(out TResultStatus\)

```csharp
void Show(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiProgressIndicator_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

