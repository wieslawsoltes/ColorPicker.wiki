# .NET Core

### Clone

```
git clone https://github.com/wieslawsoltes/ThemeEditor.git
cd ThemeEditor
```

### Publish

```
dotnet publish .\src\ThemeEditor\ThemeEditor.csproj -r win7-x64 -c Release -f netcoreapp2.1 --output ThemeEditor-publish-win7-x64
```

### Run

```
.\src\ThemeEditor\ThemeEditor-publish-win7-x64\ThemeEditor.exe
```

# Nuke Build

* https://nuke.build/getting-started.html

```
dotnet tool install -g Nuke.GlobalTool
```

### PowerShell

```
.\build.ps1 --target Compile --configuration "Release" --version-suffix "build1234"
.\build.ps1 --target Test --configuration "Release" --version-suffix "build1234"
.\build.ps1 --target Pack --configuration "Release" --version-suffix "build1234"
.\build.ps1 --target Publish --configuration "Release" --version-suffix "build1234" --publish-runtime "win7-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

### Bash

```
./build.sh --target Compile --configuration "Release" --version-suffix "build1234"
./build.sh --target Test --configuration "Release" --version-suffix "build1234"
./build.sh --target Pack --configuration "Release" --version-suffix "build1234"
./build.sh --target Publish --configuration "Release" --version-suffix "build1234" --publish-runtime "win7-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

### Azure DevOps [Windows]
```
.\build.ps1 --target Test --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)"
```

### Azure DevOps [Linux]

```
./build.sh --target Test --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)"
```

### Azure DevOps [macOS]

```
./build.sh --target Test --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)"
```

### Azure DevOps [MyGet]
```
.\build.ps1 --target Pack --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)"
```

### Azure DevOps [NuGet]

```
.\build.ps1 --target Pack --configuration $(BuildConfiguration)
```

### Azure DevOps [Publish Windows]

```
.\build.ps1 --target Publish --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)" --publish-runtime "win7-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

### Azure DevOps [Publish Ubuntu]

```
./build.sh --target Publish --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)" --publish-runtime "ubuntu.14.04-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

### Azure DevOps [Publish Debian]

```
./build.sh --target Publish --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)" --publish-runtime "debian.8-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

### Azure DevOps [Publish macOS]

```
./build.sh --target Publish --configuration $(BuildConfiguration) --version-suffix "build$(Build.BuildId)" --publish-runtime "osx.10.12-x64" --publish-framework "netcoreapp2.1" --publish-project "ThemeEditor"
```

# VersionSuffix

* https://docs.microsoft.com/en-us/dotnet/core/tools/project-json-to-csproj#version
