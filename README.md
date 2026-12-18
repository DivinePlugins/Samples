<!-- divine-metadata
summary: "Build a first Divine SDK plugin and try its in-game menu, hotkey, and target indicator."
images:
  - images/samples-cover.jpg
  - images/build-result.jpg
  - images/demo-targeting.jpg
-->

# Divine Samples

[Русский](README.ru.md)

![Blue plugin module above a graphite dock](images/samples-cover.jpg)

**Divine.ProjectTemplate** is a working C# starter project for the Divine SDK. It shows how to create a menu, handle a held key, run a periodic update in a match, and draw indicators around a selected unit. Try it in a Dota 2 practice lobby or hero demo, where you can place test units yourself.

## Build the project

1. On Windows x64, install the .NET SDK selected by the repository's `global.json`. The file also pins the `Divine.Sdk` package.
2. Clone the repository and run the build from its root. You can also open `Divine.ProjectTemplate.slnx` in Visual Studio and build the Release configuration.

```powershell
git clone https://github.com/DivinePlugins/Samples.git
cd Samples
dotnet --version
dotnet build .\Divine.ProjectTemplate.slnx -c Release
```

The Release assembly is written to `artifacts/bin/Divine.ProjectTemplate/Release/Divine.ProjectTemplate.dll`. The example was verified with .NET SDK `11.0.101` and Divine SDK `2.3.4`.

## Add it to Divine Client

1. In **Plugins**, select your test profile. Open **… → Add local plugin**.
2. Select `src/Divine.ProjectTemplate/Divine.ProjectTemplate.csproj` to let the client build it. If you built it separately, you can select `Divine.ProjectTemplate.dll` instead.
3. Enable the plugin for the selected profile and start a practice session. If you imported the project, use **Build project** in its context menu after changing the source.

## Try the example

Open **Divine.ProjectTemplate** in the in-game menu, turn on **Enable**, and hold **D**. **Combo** is the name of the hold key in the menu.

| Test | Expected behavior while holding D |
| --- | --- |
| Place two enemy units about 100 and 200 game units from the cursor. | The sample picks the closer unit, draws a yellow line to it, and issues an attack order. |
| Move the cursor so there are no eligible enemy units within 250 game units. | The sample issues a move order toward the cursor. The red circle marks the search radius. |
| Release D. | The sample stops issuing orders for this key and removes the line and circle. |

## Where to start in the source

- `global.json` selects the .NET SDK and the Divine SDK version.
- `src/Divine.ProjectTemplate/Divine.ProjectTemplate.csproj` declares the project using `Divine.Sdk`.
- `Bootstrap.cs` creates the menu in `OnMainActivate` and attaches the enable switch in `OnActivate`. `OnEnableChanged` starts or stops the 100 ms game update. `OnIngameUpdate` reads the cursor position and chooses the nearest eligible unit.
- To try your first change, set `targetDistance` in `OnIngameUpdate` to `300`, rebuild the plugin, and repeat the cursor test. The circle and the search should both use the new radius.

## Video

[Watch the 28-second quickstart (MP4)](media/project-template-quickstart.mp4). It shows the verified build command and diagrams for importing and testing the project.
