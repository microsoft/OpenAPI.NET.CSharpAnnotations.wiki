## Annotation Samples

#### Annotate Url

Example: `<url>http://localhost:9000/V1/samples</url>`

#### Annotate Path Parameter

Examples:

- Type of Path parameter is a primitive type

 `<param name="samplePathParam1" cref="float" in="header">Header param 1</param>`

- Type of Path parameter is a custom type

`<param name="samplePathParam1" cref="SampleObject1" in="header">Header param 1</param>`

- Type of Path parameter is a collection of custom type

```c#
///<param name="samplePathParam1" in="header">
/// <see cref="List{T}"/>
/// where T is <see cref="SampleObject2"/>
/// Sample path parameter
/// </param>

- Type of Path parameter is a Dictionary of custom type 

```c#
///<param name="samplePathParam1" in="header">
/// <see cref="Dictionary{TKey, TValue}"/>
/// where TKey is <see cref="SampleObject1"/>
/// where TValue is <see cref="SampleObject4"/>
/// Sample path parameter
/// </param>

- Type of Path parameter is something like List<ISampleObject4<SampleObject1, SampleObject4>>

```c#
///<param name="samplePathParam1" in="header">
/// <see cref="List{T}"/>
/// where T is <see cref="ISampleObject4{T1,T2}"/>
/// where T1 is <see cref="SampleObject1"/>
/// where T2 is <see cref="SampleObject4"/>
/// Sample path parameter
/// </param>