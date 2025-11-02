## Installation 

## Install the interpreter

Let's begin by installing the NuGet package.

| NuGet Package | Version | Download | Activity |
| --- | --- | --- | --- |
| FAST.FBasicInterpreter | [![NuGet](https://img.shields.io/nuget/v/FAST.FBasicInterpreter.svg)](https://www.nuget.org/packages/FAST.FBasicInterpreter) | [![Nuget](https://img.shields.io/nuget/dt/FAST.FBasicInterpreter.svg)](https://www.nuget.org/packages/FAST.FBasicInterpreter) | [![Last Commit](https://img.shields.io/github/last-commit/aafent/FAST.FBasic)](https://github.com/aafent/FAST.FBasic/commits/main) |

You can use Visual Studio's Nuget Package Manager, or one of the following commands:

### .NET CLI

`dotnet add package FAST.FBasicInterpreter`

### Package Manager

`Install-Package FAST.FBasicInterpreter`

## Project Setup

This is the easy part. You need absolute nothing more; so, setup your project as you plan!  
Check the following resource for further familiarization:

|Solution Name|
|---|
|FAST.FBasic|

|Project|Description|Target|
| --- | --- |---|
| FAST.FBasicInterpreter | Contains the core FBASIC interpreter and related tools. | Class Library, Nuget Package |
| FAST.FBasicInteractiveConsole | A very simple console program to test the code | Console program |
| FAST.FBasic.LibraryToolkit | All the ToolKit you need to create Libraries with statements and functions for the FBasic | Class Library, Nuget package |
| FAST.FBasic.TemplatingLibrary | A Library that uses the ToolKit to offer MS-Word Templating | Class Library, Nuget package |

*   [How to run the interpreter](Use-the-interpreter)
*   [Code examples](Examples-A1)
