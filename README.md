# Elf Agents Releases

Public release distribution for Elf Agents installers, portable archives, and checksums.

Source code is maintained separately. Do not commit source code, tokens, or secrets to this repository.

## Assets

- `ElfAgents-Setup-<version>-win-x64.exe`: Windows per-user installer.
- `ElfAgents-<version>-win-x64.zip`: Windows portable archive.
- `SHA256SUMS.txt`: SHA-256 checksums for release verification.

## Verification

```powershell
Get-FileHash .\ElfAgents-Setup-0.1.0-win-x64.exe -Algorithm SHA256
```

Compare the output hash against `SHA256SUMS.txt`.
