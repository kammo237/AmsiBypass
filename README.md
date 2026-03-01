# AMSI Bypass PoC

A simple Proof of Concept (PoC) written in C++ demonstrating an Anti-Malware Scan Interface (AMSI) bypass using in-memory patching of `amsi.dll`.

## ⚠️ Disclaimer

**This project is for educational and ethical hacking purposes only.** 
The author is not responsible for any misuse or damage caused by this code. Do not use this tool on systems you do not have explicit permission to test or audit.

## Overview

This tool dynamically loads `amsi.dll` and locates the memory address of the `AmsiScanBuffer` function. Using standard Win32 APIs (`VirtualProtect`), it modifies the memory permissions of the function and overwrites the first few instructions with a custom assembly patch. 

The patch forces `AmsiScanBuffer` to immediately return `0x80070057` (`E_INVALIDARG` / `ERROR_INVALID_PARAMETER`), which effectively instructs AMSI to stop scanning without successfully analyzing the payload or script buffer in the running process.

### Technical Details

The patch applied is for the **x64** architecture:

```nasm
mov eax, 0x80070057
ret
```

Opcodes injected: `0xB8, 0x57, 0x00, 0x80, 0xC3`

## Usage

1. Open `AmsiBypass.sln` in Visual Studio.
2. Build the solution for the **x64** architecture (Release or Debug).
3. Execute the resulting `AmsiBypass.exe`. 
4. The console will report `[+] AMSI patched successfully.` if the bypass works.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
