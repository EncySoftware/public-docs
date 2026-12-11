# <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator"></a> Interface ICamApiMachiningToolOperationsIterator

Namespace: [CAMAPI.ToolsList](CAMAPI.ToolsList.md)  
Assembly: CAMAPI.ToolsList.dll  

```csharp
[Guid("9219593F-65F7-445F-BD57-F17281690479")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachiningToolOperationsIterator
```

## Methods

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_CurrentOperationIsEmpty"></a> CurrentOperationIsEmpty\(\)

```csharp
bool CurrentOperationIsEmpty()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_GetCurrentOperationCaption"></a> GetCurrentOperationCaption\(\)

```csharp
string GetCurrentOperationCaption()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_GetCurrentOperationID"></a> GetCurrentOperationID\(\)

```csharp
string GetCurrentOperationID()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_GetCurrentOperationToolInfo"></a> GetCurrentOperationToolInfo\(\)

```csharp
ICamApiMachiningToolInfo GetCurrentOperationToolInfo()
```

#### Returns

 [ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_MoveNext"></a> MoveNext\(\)

```csharp
bool MoveNext()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

