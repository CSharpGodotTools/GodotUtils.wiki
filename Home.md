Welcome to the GodotUtils wiki!

## `Directory.Build.props`
Tired of copying `GodotUtils.dll` and `GodotUtils.xml` after build? Use post build steps in the `Directory.Build.props` file (create this file yourself locally)
```xml
<Project>
  <PropertyGroup>
    <!-- Enables local-only post-build copy -->
    <EnableGodotUtilsPostBuild>true</EnableGodotUtilsPostBuild>

    <!-- Sibling Godot projects (parent folder) -->
    <GodotProjectsRoot>$(MSBuildThisFileDirectory)..</GodotProjectsRoot>

    <GodotProject1>$(GodotProjectsRoot)\Space-Game-v6</GodotProject1>
    <GodotProject2>$(GodotProjectsRoot)\Template</GodotProject2>
  </PropertyGroup>
</Project>
```