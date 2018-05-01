Welcome to the OpenAPI.NET C# Annotation Document Generator wiki!

### Introduction

OpenAPI.NET C# Document Generator utilizes native VS XML annotations to construct the OpenAPI document for the service. 

First, make sure that you have enabled your XML annotations for your project to be dropped as part of the Build output. This XML file is needed as an input to the C# Comment Reader.

To do so, in Visual Studio, right click on your project and Select _Properties_. Then choose the _Build_ tab, scroll down to _Output_ section and ensure that _XML documentation file_ is checked. Set the file path to: `bin\[YourServiceName].XML` or another file path of your choosing.

### Annotation Guides

* [Buildable Code Sample](https://github.com/Microsoft/OpenAPI.NET.CSharpComment/tree/master/test/Microsoft.OpenApi.CSharpAnnotations.DocumentGeneration.Tests.SampleApis/Controllers).

* [C# Comment Tag-By-Tag Guide](https://github.com/Microsoft/OpenAPI.NET.CSharpComment/wiki/C%23-Comment-Tag-Guide).

* [C# Comment Samples](https://github.com/Microsoft/OpenAPI.NET.CSharpComment/wiki/C%23-Comment-Samples)

* [Advanced Configuration XML](https://github.com/Microsoft/OpenAPI.NET.CSharpComment/wiki/Advanced-Configuration-XML) : This allows you to control which operations to include or exclude from the resulting documents or add certain annotations to all or some operations.