
## 1. Understanding MSIX Manifest Fields

- **Package Name/Package ID** (`Identity Name`) – must be globally unique; (for example `CMC.7z`).
- **Version** (`Identity Version`) – four-part version string 
- **Publisher** (`Identity Publisher`) – usually the subject of the signing certificate, e.g., `CN=CMC-TEST`. 
- **App DisplayName / Entry DisplayName** – shown in Start/Menu listings for each app entry defined under `Applications`. **Each entry must have a unique DisplayName**; if two entries share the same name, Windows shells will fold them into a single grouped entry.

## 2. WinApp CLI

WinApp CLI is required for generating certificates and packaging menu apps.

1. Download WinApp CLI from the official releases page: <https://github.com/microsoft/winappcli/releases>.
2. Choose one of the following packages:
   - `winappcli_x64.msix`: install it, then set **Settings → WinApp CLI path** to the installed `winapp.exe`.
   - `winappcli-x64.zip`: extract the archive and set **Settings → WinApp CLI path** to the extracted `winapp.exe` absolute path.


## 3. Menu Package Id and Prefix

This tools app use the package id prefix to query already installed application packages.    
Use standard characters.   
sample:
```
prefix    : CMCXX.
package id: CMCXX.7z
```
## 4. Add To Start Menu

If you check Add To Start Menu, the installed menu package will appear in the Start Menu. You can also open the installed menu package in Menu Editor. 
If you don't check it, it cannot be opened. 
Of course, if you don't mind, it's best not to disable it.





