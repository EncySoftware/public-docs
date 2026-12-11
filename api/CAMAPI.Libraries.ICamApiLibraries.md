# <a id="CAMAPI_Libraries_ICamApiLibraries"></a> Interface ICamApiLibraries

Namespace: [CAMAPI.Libraries](CAMAPI.Libraries.md)  
Assembly: CAMAPI.Libraries.dll  

```csharp
[Guid("499E8364-296A-49A0-A615-5D0E8F257CDF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiLibraries
```

## Methods

### <a id="CAMAPI_Libraries_ICamApiLibraries_GetLibraries_CAMAPI_Libraries_TCamApiLibraryKind_CAMAPI_ResultStatus_TResultStatus__"></a> GetLibraries\(TCamApiLibraryKind, out TResultStatus\)

```csharp
ICamApiLibraryIterator GetLibraries(TCamApiLibraryKind Kind, out TResultStatus ResultStatus)
```

#### Parameters

`Kind` [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiLibraryIterator](CAMAPI.Libraries.ICamApiLibraryIterator.md)

