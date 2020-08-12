This page describes the process for creating NuGet packages for the Cities: Skylines libraries. This provides a more convenient way to provide references for mod projects.

## Overview

Cities: Skylines assemblies are found in this folder on Windows:

* C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\Cities_Data\Managed

The initial libraries that need to be made into packages are:

* Assembly-CSharp.dll
* ColossalManaged.dll
* ICities.dll

ICities.dll contains the `IUserMod` interface which is the base interface for all mods. It is not currently clear what functionality each assembly provides.

As of this writing, the design for this mod does not include an in-game user interface. If this becomes part of the design, then additional assemblies need to be packaged.

## Process

For each assembly, create a .nuspec file.

* **ID.** The package ID begins with CitiesSkylinesInsights to serve as a root namespace for differentiating packages for this project from other developers that may create similar packages based on the Cities: Skylines assemblies.

* **Version.** The package version should match the Cities: Skylines game version in which the source assemblies were released. It does not appear that the assemblies themselves follow a consistent versioning scheme. See https://skylines.paradoxwikis.com/Patches.

* **Dependencies.** Include a dependency declaration for the target framework of the packaged assembly. Using a tool such as JetBrains dotPeek can help determine the required framework version.

Run `nuget.exe` to package the assembly.

> `nuget.exe pack {filename}.nuspec -OutputDirectory ..`

## Notes

To create additional packages, follow the pattern of the existing packages.

The packages build folder contains a command file for building the packages.

The NuGet executable is not included with Visual Studio. For convenience, the current version as of this writing is included in the packages build folder.

## Resources

**NuGet Documentation**
https://docs.microsoft.com/en-us/nuget/

**Ambient Sounds Tuner.** The developer of this mod took a similar approach first packaging Cities: Skylines assemblies into NuGet packages instead of directly referencing them.
https://github.com/Archomeda/csl-ambient-sounds-tuner