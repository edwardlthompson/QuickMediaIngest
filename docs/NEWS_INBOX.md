# News Inbox

Auto-collected inbox of news, upstream updates, security fixes, and ideas relevant to this repo, appended daily by News Bot.
A Cursor planning agent should review these items and fold the useful ones into BUILD_PLAN; entries are append-only, newest at the bottom.


## 2026-11-13

**News and updates**

- .NET November servicing (10.0.15 / 9.0.23 / 8.0.34) fixes ~25 CVEs; CVE-2026-118747 also needs a System.Formats.Cbor NuGet update. [source](https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-november-2026-servicing-updates/)
- .NET 11 is GA, including WPF/WinForms/Windows Desktop. [source](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/)
- Lightroom Classic 16.0: import filter bar, Vectorscope, AF-point overlays; drops macOS 14 support. [source](https://helpx.adobe.com/lightroom-classic/desktop/introduction-to-lightroom-classic/release-notes.html)

**Tasks for the planning agent**

- [x] Rebuild on .NET 8.0.34 SDK/runtime — Ships the November security fixes to users of the WPF app. Label: `[AGENT]` · Priority: P1 · https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-november-2026-servicing-updates/ (synced to BUILD_PLAN)
- [ ] Plan a .NET 11 target migration — A newer runtime keeps the app on a supported, current line. Label: `[AGENT]` · Priority: P3 · https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/
- [ ] Borrow LrC 16 import filters (file type, rating, label) — Feature ideas for faster, filtered ingest. Label: `[AGENT]` · Priority: P3 · https://helpx.adobe.com/lightroom-classic/desktop/introduction-to-lightroom-classic/release-notes.html

## 2026-11-25

**News and updates**

- Socket found 13 malicious NuGet packages (Nov 23) that pose as WinUI 3 and WPF button controls in fake 'home assessment' job projects for Windows .NET developers; building or running them pulled a further payload and staged a DLL side-loading pair. No action unless someone installs an unsolicited assessment zip; do not add those packages. [Socket](https://socket.dev/blog/malicious-nuget-packages-fake-job-assessments)

## 2026-12-09

**News and updates**

- .NET 8 and .NET 9 reached end of support on Nov 10, 2026, and Microsoft's [December 8 servicing update](https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/) is the first Patch Tuesday they don't get. It fixes 26 CVEs in .NET 10 ([10.0.16](https://github.com/dotnet/core/releases/tag/v10.0.16)) and .NET 11 (11.0.1), including a .NET remote code execution bug (CVE-2026-133293), two Microsoft QUIC RCEs (CVE-2026-135352, CVE-2026-139922), a NuGet client RCE in the .NET 10 SDK (CVE-2026-136567), two .NET security feature bypasses and a long list of ASP.NET Core denial-of-service fixes; Microsoft's advice is to move to .NET 10 or 11 immediately. QuickMediaIngest still pins SDK `8.0.422` in global.json and in every `actions/setup-dotnet` step (build.yml, ci.yml) and targets `net8.0` / `net8.0-windows`, so the WPF app and the Avalonia desktop build now ship on an unpatched runtime. The open 2026-11-13 row "Rebuild on .NET 8.0.34" is superseded: 8.0.x gets no more fixes, so the planning agent can retire it once the .NET 10 move lands.

**Tasks for the planning agent**

- [x] Move QuickMediaIngest to .NET 10 LTS: retarget `net8.0`/`net8.0-windows` to `net10.0`/`net10.0-windows`, set global.json to SDK 10.0.116 or later, update every `setup-dotnet` pin, bump Microsoft.* packages to 10.0.16, then run the WPF/Avalonia test suites — Since Nov 10 .NET 8 gets no security fixes, and December's 26 CVEs (incl. .NET and QUIC RCEs) are fixed only in .NET 10/11. Label: `[AGENT]` · Priority: P1 · https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/ (synced to BUILD_PLAN)
