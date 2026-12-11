# <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper"></a> Class PmiDrawnTextHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)

```csharp
public static class PmiDrawnTextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiDrawnTextHelper](CAMAPI.DotnetHelper.PmiDrawnTextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper_Angle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiDrawnText__"></a> Angle\(ComWrapper<ICamApiPmiDrawnText\>\)

Angle of the text base line from vX of the plane about its vZ, in degrees

```csharp
public static double Angle(this ComWrapper<ICamApiPmiDrawnText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiDrawnText__"></a> Height\(ComWrapper<ICamApiPmiDrawnText\>\)

Height of the characters

```csharp
public static double Height(this ComWrapper<ICamApiPmiDrawnText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper_Lines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiDrawnText__"></a> Lines\(ComWrapper<ICamApiPmiDrawnText\>\)

Lines of the text separated by CR LF, the CAD markup decoded as ICamApiPmi.Text tells

```csharp
public static string Lines(this ComWrapper<ICamApiPmiDrawnText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper_Position_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiDrawnText__"></a> Position\(ComWrapper<ICamApiPmiDrawnText\>\)

Start of the first line of the text in model coordinates

```csharp
public static TST3DPoint Position(this ComWrapper<ICamApiPmiDrawnText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_PmiDrawnTextHelper_Role_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiDrawnText__"></a> Role\(ComWrapper<ICamApiPmiDrawnText\>\)

Role of the text in the annotation

```csharp
public static TCamApiPmiTextRole Role(this ComWrapper<ICamApiPmiDrawnText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

#### Returns

 [TCamApiPmiTextRole](CAMAPI.GeomModel.TCamApiPmiTextRole.md)

