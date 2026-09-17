# ModTemplate

The scaffold every Zei33 RimWorld mod is cloned from. It builds clean and installs, and every clone
inherits its project file, build script and `.gitignore`. What those three files guarantee, and why,
is below. Read it before changing any of them.

Not a Workshop item. packageId `Zei33.ModTemplate`, Harmony id `com.zei33.modtemplate`, namespace `ModTemplate`.

## Layout

| Path | Contents |
| --- | --- |
| `1.6/ModEntry.cs` | `ModTemplateMod : Mod`, constructs Harmony and calls `PatchAll()` |
| `1.6/{Core,Jobs,Patches,Designators,Utils}/` | Empty, each holds a placeholder `.md` so git keeps the folder |
| `1.6/Languages/<Lang>/Keyed/ModTemplate_Keys.xml` | Nine languages, all empty `<LanguageData>` |
| `1.6/Libraries/0Harmony.dll` | 2.3.6.0, reference only, stripped by build.sh |
| `About/About.xml` | Name, author Zei33, modVersion, packageId, Harmony dependency |
| `Documentation/` | Architecture.md and Features.md, generic template prose |

## Cloning it

Rename in one pass: `ModTemplate.csproj`, `rimworld-mod-template.sln` (and the project name inside it),
the namespace, the `Mod` subclass, the Harmony id, `About.xml` (name, packageId, description), the
`Languages/*/Keyed/ModTemplate_Keys.xml` files, the sln name, the allow-listed assembly name and the
install folder in `build.sh`, and the log line in `ModEntry.cs`.

## Build

```sh
export FrameworkPathOverride=/opt/homebrew/opt/mono/lib/mono/4.7.2-api
dotnet build rimworld-mod-template.sln -c Release
```

`./build.sh` builds Release then deletes and replaces `$RimWorldDir/Mods/ModTemplate`. Destructive to
that folder. Do not run it to check something.

## What the build setup guarantees

`ModTemplate.csproj`, `build.sh` and `.gitignore` were corrected on 2026-09-17, and the same fix went
into all eight repos the same day, so the template and every clone now agree. `ModTemplate.csproj` is
byte-identical to the other seven apart from the project name. Verified by building from clean: zero
warnings, zero errors, and `1.6/Assemblies/net472` holding only `ModTemplate.dll` and `ModTemplate.pdb`.

Each of the points below is load-bearing. Undo one and the breakage is quiet.

1. Every `Reference` has a real HintPath, `$(RimWorldManaged)/<Name>.dll`. The `UnityEngine` reference
   used to read `$(Filename)$(Extension)`. `Filename` and `Extension` are well-known item metadata,
   written `%(Filename)`, not properties, so both expanded to nothing and the HintPath pointed at the
   directory. MSBuild reports an unresolved reference as `warning MSB3245`, not an error, so the build
   still says it succeeded and code touching the missing assembly fails to compile for no visible reason.
2. `UnityEngine.IMGUIModule` and `UnityEngine.TextRenderingModule` are both referenced. `GUI`, `Event`,
   `EventType` and `GUIStyle` live in the IMGUI module, and text rendering needs the other. Neither one
   arrives with `UnityEngine` or `UnityEngine.CoreModule`, so a mod that draws anything needs them named.
3. `<Private>false</Private>` on every `Reference`, plus `CopyLocalLockFileAssemblies=false`. RimWorld
   loads every DLL it finds in a mod's Assemblies folder, so a game assembly copied in beside the mod's
   own gets loaded a second time. Without these, MSBuild copies the whole dependency closure of
   `Assembly-CSharp` and `UnityEngine.CoreModule` into `1.6/Assemblies/net472`: 31 game DLLs, including
   `Assembly-CSharp.dll` at 15.7MB.
4. `build.sh` allow-lists the mod's own assembly,
   `find release/1.6/Assemblies/net472 -type f ! -name 'ModTemplate.dll' -delete`. The old version
   blocked `Unity*` and `Assembly*` by name, which let `ISharpZipLib.dll` and
   `com.rlabrecque.steamworks.net.dll` through to the Workshop, and whose `rm` globs aborted the script
   under `set -e` as soon as nothing matched them.
5. `build.sh` exits with a message when `RimWorldDir` is unset, before it deletes anything.
6. `.gitignore` ignores `1.6/Assemblies/net472/` outright rather than two DLL name patterns, so nothing
   built can be committed by accident.

The three published mods (SimpleImprove, BiosculpterDetox, ChronoSave) build clean now, but their live
Workshop builds were last uploaded in August 2025 and still carry `ISharpZipLib.dll` and
`com.rlabrecque.steamworks.net.dll`. That only clears on the next upload.
