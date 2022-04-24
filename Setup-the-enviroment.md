1. Download [cmake](https://cmake.org/download/)
2. Download [MSVC 17.x.x](https://visualstudio.microsoft.com/ru/vs/) with c++ support development.
3. Setup [vcpkg](https://github.com/microsoft/vcpkg) following the [guide](https://github.com/microsoft/vcpkg#quick-start-windows)
4. Install opencv2: `vcpkg.exe install opencv2:x64-windows`
5. Install boost: `vcpkg.exe install boost:x64-windows`
6. Install glm: `vcpkg.exe install glm:x64-windows`
7. Install tbb: `vcpkg.exe install tbb:x64-windows`
8. Install range-v3: `vcpkg.exe install range-v3:x64-windows`
9. Install rapidjson: `vcpkg.exe install rapidjson:x64-windows`
10. Add `VCPKG_HOME\installed\x64-windows\bin` and `VCPKG_HOME\installed\x64-windows\debug\bin` to your PATH
11. Download [Visual Studio Code](https://code.visualstudio.com/)
12. Setup VScode extensions:
    * [C/C++ Microsoft Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
    * [CMake Intergration](https://marketplace.visualstudio.com/items?itemName=go2sh.cmake-integration-vscode)
    * [Hex Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor)