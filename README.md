# ChatFC27 Windows agent | Nexus Mods source review

## Release provenance

- Archived installer filename: ChatFC27-Agente-Windows-x64.exe
- Windows file version: 1.2.0
- SHA-256: f07fcd988eb6ff0774edfc8a17e0acb38949666c1a96248a7cab7d5abe8d25df
- The SHA-256 matches the local 1.2.0 release manifest. The Nexus upload hash was unavailable for comparison.
- original-1.2.0 contains the PowerShell and Lua source scripts, documentation and icon extracted directly from that archived installer without running it.
- source-reference-1.2.7 contains the available later Windows installer definition, launcher C# source, Rust codec source with Cargo lockfile and the files packaged by that installer.
- The exact historical NSIS, C# and Rust source revision for 1.2.0 was not located. The later reference does not reproduce 1.2.0. No commit or tag for that exact version was verified.

## Building the 1.2.7 reference on Windows x64

Use PowerShell from the source-reference-1.2.7 directory. The build needs Rust with the x86_64-pc-windows-msvc target, the MSVC linker and Windows SDK, .NET Framework 4.x csc.exe, and NSIS 3.13.

1. Run the following to build the Rust codec and copy it into the installer inputs.

       $env:CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS = '-C target-feature=+crt-static'
       cargo build --release --locked --target x86_64-pc-windows-msvc --manifest-path agent/Cargo.toml
       if ($LASTEXITCODE -ne 0) { throw 'Codec build failed' }
       Copy-Item agent/target/x86_64-pc-windows-msvc/release/chatfc27-codec.exe agent/chatfc27-codec.exe

2. Build the Windows launcher.

       New-Item -ItemType Directory -Path dist -Force
       $csc = Join-Path $env:WINDIR 'Microsoft.NET/Framework64/v4.0.30319/csc.exe'
       & $csc /nologo /target:winexe /platform:x64 /reference:System.Windows.Forms.dll /win32icon:agent/ChatFC27.ico /out:dist/ChatFC27.exe scripts/AgentLauncher.cs
       if ($LASTEXITCODE -ne 0) { throw 'Launcher build failed' }

3. Compile the installer. Add NSIS to PATH or use the full path to makensis.exe.

       makensis.exe /WX /INPUTCHARSET UTF8 scripts/agent-installer.nsi
       if ($LASTEXITCODE -ne 0) { throw 'Installer build failed' }

Output: dist/ChatFC27-Agente-Windows-x64.exe
