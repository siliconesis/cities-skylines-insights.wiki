This page describes the process for creating NuGet packages for the Cities: Skylines libraries. This provides a more convenient way to provide references for mod projects.

## Overview

Cities: Skylines assemblies are found in this folder on Windows:

* C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\Cities_Data\Managed

The libraries that are packaged include:

* Assembly-CSharp.dll
* ColossalManaged.dll
* ICities.dll
* UnityEngine.dll
* UnityEngine.UI.dll

See [CS Assemblies](https://skylines.paradoxwikis.com/CS_Assemblies) in the Cities: Skylines developer guide for more information.

## Process

For each assembly, create a .nuspec file.

* **ID.** The package ID is composed of CitiesSkylines and the name of the assembly the package contains.

* **Version.** The package version should match the Cities: Skylines game version in which the source assemblies were released. It does not appear that the assemblies themselves follow a consistent versioning scheme. See [patches](https://skylines.paradoxwikis.com/Patches).

* **Dependencies.** Include a dependency declaration for the target framework of the packaged assembly. Using a tool such as JetBrains dotPeek can help determine the required framework version. For Cities: Skylines, it must target .NET Framework 3.5.

Run `nuget.exe` to package the assembly.

> `nuget.exe pack {filename}.nuspec -OutputDirectory ..`

## Notes

To create additional packages, follow the pattern of the existing packages.

The packages build folder contains a command file for building the packages.

The NuGet executable is not included with Visual Studio. For convenience, the current version as of this writing is included in the packages build folder.

The game uses .NET Framework 3.5 (CLR 2.0). Using a newer .NET Framework version can result in runtime errors. The game may successfully load the mod, but an error will occur as soon as a type or method is encountered that not exist in .NET Framework 3.5. Using .NET Core results in a mod that does not load at all.

## Resources

**NuGet Documentation**
https://docs.microsoft.com/en-us/nuget/

**Ambient Sounds Tuner.** The developer of this mod took a similar approach first packaging Cities: Skylines assemblies into NuGet packages instead of directly referencing them.
https://github.com/Archomeda/csl-ambient-sounds-tuner