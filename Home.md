Demonstration of realistic, software-only BitLocker bypasses by exploiting Bitpixie using the code found in the [associated git repository](https://github.com/martanne/bitpixie/).

See also the accompanying Compass Security blog post [Bypassing BitLocker Encryption: Bitpixie PoC and WinPE Edition](https://blog.compass-security.com/2025/05/bypassing-bitlocker-encryption-bitpixie-poc-and-winpe-edition/).

# Linux

[bitpixie-linux.webm](https://github.com/user-attachments/assets/255b83e0-22a3-4442-9f15-ab3093e2450c)

# WinPE

[bitpixie-winpe.webm](https://github.com/user-attachments/assets/c9431354-7c3f-4a22-8fc8-2c300cc77410)

> [!note]
> The WinPE-based exploitation strategy is [less reliable](https://github.com/martanne/bitpixie/issues/3) than its Linux-based counterpart.

## Exploitation Log

| Hardware | Boot.wim version / size / construction | Reboot mechanism (direct / recovery environment) | Comments |
|----------|----------------------------------------|--------------------------------------------------|----------|
| Lenovo Thinkpad X1 Carbon Gen 11 21HMCTO1WW | Windows 10 1709, 312MB, Windows Setup removed, [details](https://github.com/martanne/bitpixie/issues/3#issuecomment-3001659622) | Direct | See video above |
| HP ProBook 440 G9 | default that comes with git clone & make | ?? | Struggled with too big offset (integer overflow). Had to obtain BCD via USB as cmd was disabled in advanced start options |