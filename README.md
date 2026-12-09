# Pusu

Standalone cross-platform CLI and interactive terminal playground by [Pushkar Biring](https://www.pushkarbiring.com).

- **Overview:** https://www.pushkarbiring.com/pusu
- **Browser Playground:** https://www.pushkarbiring.com/pusu/playground
- **Documentation:** https://www.pushkarbiring.com/pusu/docs
- **Changelog:** https://www.pushkarbiring.com/pusu/changelog

## Install

**Windows (PowerShell):**
```powershell
iwr https://pushkarbiring.com/pusu/install.ps1 -OutFile $env:TEMP\pusu-install.ps1; & $env:TEMP\pusu-install.ps1
```

**macOS & Linux:**
```bash
curl -fsSL https://pushkarbiring.com/pusu/install.sh | bash
```

All official standalone binaries and `checksums.txt` are published in [Releases](https://github.com/pushkarbiring/pusu/releases) and verified via SHA-256 during installation.

## Uninstall

**Windows (PowerShell):**
```powershell
iwr https://pushkarbiring.com/pusu/install.ps1 -OutFile $env:TEMP\pusu-rm.ps1; & $env:TEMP\pusu-rm.ps1 -Uninstall
```

**macOS & Linux:**
```bash
curl -fsSL https://pushkarbiring.com/pusu/install.sh | bash -s -- --uninstall
```

## License

Released under the [Pusu Personal Use License (PPUL v1.0.0)](./LICENSE.md).
