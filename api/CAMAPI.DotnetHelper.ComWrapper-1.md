# <a id="CAMAPI_DotnetHelper_ComWrapper_1"></a> Class ComWrapper<T\>

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Wrapper over COM interop for marshaling objects. It is used to give access to COM objects from any thread

```csharp
public class ComWrapper<T> : IDisposable
```

#### Type Parameters

`T` 

Any COM object

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ComWrapper<T\>](CAMAPI.DotnetHelper.ComWrapper\-1.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ComWrapper_1__ctor__0_"></a> ComWrapper\(T?\)

Create wrapper for COM object

```csharp
public ComWrapper(T? comObject)
```

#### Parameters

`comObject` T?

Object that implements COM interface

### <a id="CAMAPI_DotnetHelper_ComWrapper_1__ctor_System_IntPtr_"></a> ComWrapper\(nint\)

Create wrapper for COM object

```csharp
public ComWrapper(nint objPointer)
```

#### Parameters

`objPointer` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to COM object

## Properties

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Instance"></a> Instance

Copy of COM-object, which is accessible from any thread. It is thread-safe, but
requires additional resources to store objects for each thread

```csharp
[Obsolete("Do not use .It to call COM methods directly — use Invoke or extension methods to ensure correct apartment threading.")]
public T? Instance { get; }
```

#### Property Value

 T?

#### Remarks

Do NOT call COM methods directly on the returned object (e.g. <code>wrapper.It.SomeProperty</code>)
unless you are certain you are on the wrapper's source thread. Calling COM methods from the
wrong apartment (STA vs MTA) causes threading violations. Use <code>Invoke</code> or the
corresponding extension methods instead.

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_IsNull"></a> IsNull

Wrapped COM-object is null

```csharp
public bool IsNull { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_It"></a> It

Instance but with additional null reference check.

```csharp
[Obsolete("Do not use .It to call COM methods directly — use Invoke or extension methods to ensure correct apartment threading.")]
public T It { get; }
```

#### Property Value

 T

#### Remarks

Do NOT call COM methods directly on the returned object (e.g. <code>wrapper.It.SomeProperty</code>)
unless you are certain you are on the wrapper's source thread. Calling COM methods from the
wrong apartment (STA vs MTA) causes threading violations. Use <code>Invoke</code> or the
corresponding extension methods instead.

## Methods

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_AsInstanceOf__1"></a> AsInstanceOf<TTarget\>\(\)

Checks whether the wrapped COM object implements <code class="typeparamref">TTarget</code>,
and if so, returns an independent wrapper for that interface; <code>null</code> otherwise.

```csharp
public ComWrapper<TTarget>? AsInstanceOf<TTarget>() where TTarget : class
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<TTarget\>?

#### Type Parameters

`TTarget` 

#### Remarks

The returned wrapper owns its own AddRef/Release on the underlying COM object, so its
lifetime is independent of the original.

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_AsInstanceOfOrThrow__1"></a> AsInstanceOfOrThrow<TTarget\>\(\)

Same as [AsInstanceOf\<TTarget\>()](CAMAPI.DotnetHelper.ComWrapper-1.md#CAMAPI_DotnetHelper_ComWrapper_1_AsInstanceOf__1), but throws `System.InvalidCastException`
instead of returning <code>null</code> when the wrapped COM object does not implement
<code class="typeparamref">TTarget</code>.

```csharp
public ComWrapper<TTarget> AsInstanceOfOrThrow<TTarget>() where TTarget : class
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<TTarget\>

#### Type Parameters

`TTarget` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Dispose"></a> Dispose\(\)

Cleanup resources

```csharp
public void Dispose()
```

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Equals_System_Object_"></a> Equals\(object?\)

Compares two wrappers by reference

```csharp
public override bool Equals(object? obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Invoke_System_Action__0__"></a> Invoke\(Action<T\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md)

```csharp
public void Invoke(Action<T> action)
```

#### Parameters

`action` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<T\>

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Invoke_System_Func__0_CAMAPI_ResultStatus_TResultStatus__"></a> Invoke\(Func<T, TResultStatus\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md)

```csharp
public void Invoke(Func<T, TResultStatus> actionWithStatus)
```

#### Parameters

`actionWithStatus` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<T, [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)\>

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Invoke__1_System_Func__0___0__"></a> Invoke<T1\>\(Func<T, T1?\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md).
Special method to return the result of action

```csharp
public T1 Invoke<T1>(Func<T, T1?> func)
```

#### Parameters

`func` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<T, T1?\>

#### Returns

 T1

#### Type Parameters

`T1` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_Invoke__1_System_Func__0_System_ValueTuple___0_CAMAPI_ResultStatus_TResultStatus___"></a> Invoke<TReturn\>\(Func<T, \(TReturn Result, TResultStatus Status\)\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md).
Controls if the result of action is successful or not to throw it

```csharp
public TReturn Invoke<TReturn>(Func<T, (TReturn Result, TResultStatus Status)> func)
```

#### Parameters

`func` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<T, \(TReturn [Result](https://learn.microsoft.com/dotnet/api/system.valuetuple\-\-\-0,camapi.resultstatus.tresultstatus\-.result), [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) [Status](https://learn.microsoft.com/dotnet/api/system.valuetuple\-\-\-0,camapi.resultstatus.tresultstatus\-.status)\)\>

#### Returns

 TReturn

#### Type Parameters

`TReturn` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_InvokeAndWrap__1_System_Func__0___0__"></a> InvokeAndWrap<TResult\>\(Func<T, TResult?\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md).
Create COM wrapper for the result of action. The result must be returned by a COM call
or be the action's argument itself: a stored RCW returned as is gets released

```csharp
public ComWrapper<TResult> InvokeAndWrap<TResult>(Func<T, TResult?> func) where TResult : class
```

#### Parameters

`func` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<T, TResult?\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<TResult\>

#### Type Parameters

`TResult` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_InvokeAndWrap__1_System_Func__0_System_ValueTuple___0_CAMAPI_ResultStatus_TResultStatus___"></a> InvokeAndWrap<TResult\>\(Func<T, \(TResult ComObject, TResultStatus Status\)\>\)

Code to executed with current COM-object. Code runs on the calling thread when that thread
reaches the object directly, otherwise on an MTA thread of [MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md).
Controls if the result of action is successful or not to throw it. Create COM wrapper
for a result of action

```csharp
public ComWrapper<TResult> InvokeAndWrap<TResult>(Func<T, (TResult ComObject, TResultStatus Status)> func) where TResult : class
```

#### Parameters

`func` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<T, \(TResult [ComObject](https://learn.microsoft.com/dotnet/api/system.valuetuple\-\-\-0,camapi.resultstatus.tresultstatus\-.comobject), [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) [Status](https://learn.microsoft.com/dotnet/api/system.valuetuple\-\-\-0,camapi.resultstatus.tresultstatus\-.status)\)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<TResult\>

#### Type Parameters

`TResult` 

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_TransferOwnership"></a> TransferOwnership\(\)

Transfers internal ownership of COM pointers and cached per-thread objects to a new ComWrapper instance.
After transfer, the current wrapper becomes empty (its pointers are set to zero and caches cleared)
and is marked as disposed so its Dispose() will not release transferred resources.
Use this to move a freshly created local wrapper (for example, created with ComWrapper.Create(...))
into a long-lived variable without leaking or double-releasing COM handles.

```csharp
public ComWrapper<T> TransferOwnership()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

### <a id="CAMAPI_DotnetHelper_ComWrapper_1_TransferOwnership_CAMAPI_DotnetHelper_ComWrapper__0__"></a> TransferOwnership\(ComWrapper<T\>\)

Transfers ownership from another ComWrapper to the current one. Use this to work variables, created inside
some loops, so there lifecycle is too short

```csharp
public void TransferOwnership(ComWrapper<T> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

