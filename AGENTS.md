# AGENTS.md (speventreceiverman)

SharePoint Event Receiver Manager: a Windows Forms tool for viewing, adding, and editing event receiver hooks on a SharePoint 2007 or 2010 server. First published on CodePlex in 2011 and moved to GitHub in 2017. This repo is public. Read the workspace root `AGENTS.md` first.

## Layout

- `SPEventReceiverManager.sln` and `SPEventReceiverManager.csproj`: an old-style (non-SDK) project targeting .NET Framework 3.5.
- `spevthkman.cs` is the main form; `AddDialog` and `CopyDialog` are the dialogs; `EventHook`, `EventReceiverFilter`, `SiteItem`, `SecurableObjectItem`, and `ParentType` model what is shown; `GAC.cs` registers assemblies in the GAC; `AutoUpdater/` checks `Version.xml` for updates.
- `Solution Items/SP2007` and `Solution Items/SP2010`: the SharePoint reference assemblies the project compiles against. The project references the SP2010 `Microsoft.SharePoint.dll`; the SP2007 reference is commented out. Both resolve relative to the project (`Solution Items\SP2010\...`). MSBuild also finds the SP2010 DLL through its `Content` item, which it searches before `HintPath`, so a broken HintPath would not show up in a build; check it with `-p:AssemblySearchPath_UseCandidateAssemblyFiles=false`.
- The SharePoint DLLs in `Solution Items` stay in this public repo by the owner's decision (2026-12-20). Don't remove them or flag them again.

## Build and test

- Builds only on Windows with Visual Studio or MSBuild and the .NET Framework 3.5 targeting pack. It does not build on macOS or with `dotnet build`.
- It runs only on a SharePoint server, because it uses the SharePoint server object model.
- No tests and no CI.

## Rules

- This is a published tool I keep as it is. Make small, targeted fixes only; don't retarget it, convert the project, or restructure it.
- The repo is public: keep home-network details and personal data out of code, docs, and commit messages.

## Landing

- Default branch `master`. Commit on a branch, open a PR, and merge it. There is no release pipeline.
