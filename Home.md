Welcome to the BinDiff wiki!

Some info about project/build:
* You need a Visual Studio 2015 and higher to build this application. The binary files are still available at https://sourceforge.net/projects/nvbindiff/files/ place. They are the same, I'm just preparing to make the project portable (Linux/etc.).
* Run cmake-gui (you need 3.15 cmake at least), select desired tool-chain (Visual Studio x86/x64 are supported for now) and build the binary.
1. Enable USE_ASM if you have MS Assembler (ML64.exe) installed with your Visual Studio.
2. Enable MULTITHREADED if you want to use speedup the processing. Note - I'm not 100% sure if it works properly. Use on your own risk. The real difference is not so big (mostly limited by disk speed), so right now it's safer not to use this option. The future version will be more carefully tested.
3. Enable STATIC_RUNTIME if you want a self-contained exe file (that doesn't require vc_redist installations).
* Soon I will refurbish BinDiff to make it in pure c/cpp, so you use it in Linux/VMware directly, etc.