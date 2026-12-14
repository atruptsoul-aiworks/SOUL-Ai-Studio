================================================================================
                                SOUL AI STUDIO
================================================================================

Soul Ai Studio is a fast, offline, cross-platform desktop application for local
AI image generation, powered by stable-diffusion.cpp (Vulkan) and built with
a clean dark-mode interface.

No Python, Git, or developer tools are required—just install or launch, point
the app to your local model folder, and start generating.


--------------------------------------------------------------------------------
KEY FEATURES
--------------------------------------------------------------------------------
* 100% Offline & Portable: Bundles all required runtime libraries and sd-cli.
* Cross-Platform: Native builds for Windows 10/11 (.exe) and Linux (.AppImage).
* Model Profiles & Fixed Settings: Save per-model defaults (Main Model, Text
  Encoder, Vision Projector, VAE, Width, Height, Steps, CFG Scale) via the
  "Model Settings" dialog.
* Smart Recall: Every generated image's prompt and parameters are saved
  automatically. Click "Recall" on any gallery image to choose between loading
  "Only Prompt" or "Prompt & All Settings".
* Clean Metadata Database: All image metadata is stored in a single SQLite
  database (MetaData/metadata.db), keeping your Output folder clutter-free.
* Reference Image & LoRA Support: Easily attach reference photos (-r) and
  toggle multiple LoRAs with individual weight controls.


--------------------------------------------------------------------------------
SYSTEM REQUIREMENTS
--------------------------------------------------------------------------------
* Operating System:
  - Windows: 64-bit Windows 10 or Windows 11
  - Linux: 64-bit modern distro (Ubuntu 24.04+, Zorin OS 18+, Mint 22+, etc.)
* Graphics (GPU): Vulkan-capable GPU (AMD, NVIDIA, or Intel) with up-to-date
  graphics drivers. (CPU fallback is available by changing the Backend field.)
* Model Files: AI models (.gguf, .safetensors, .ckpt) are NOT included. You
  must provide your own model files.


--------------------------------------------------------------------------------
INSTALLATION & USAGE
--------------------------------------------------------------------------------

[ WINDOWS ]
1. Download "SoulAiStudio_Setup.exe" from the latest GitHub Release.
2. Double-click the installer to run it.
   (Note: If Windows SmartScreen displays "Windows protected your PC", click
   "More info" -> "Run anyway".)
3. Follow the setup wizard. It automatically installs any required Visual C++
   runtime components and creates a Desktop shortcut.
4. Launch "Soul Ai Studio", click "+ Add" under MODEL, and select your model
   folder.

[ LINUX (AppImage) ]
1. Download "Soul_Ai_Studio-x86_64.AppImage" from the latest GitHub Release.
2. Make the file executable:
   - Right-click -> Properties -> Permissions -> "Allow executing file as
     program"
   - Or via terminal: chmod +x Soul_Ai_Studio-x86_64.AppImage
3. Double-click the AppImage to launch it.
   (Note: If it does not open on newer Ubuntu/Zorin systems, install FUSE with
   "sudo apt install libfuse2t64" or run it from terminal using:
   ./Soul_Ai_Studio-x86_64.AppImage --appimage-extract-and-run)
4. Ensure Vulkan drivers are installed (libvulkan1 and mesa-vulkan-drivers for
   AMD/Intel, or proprietary NVIDIA drivers).


--------------------------------------------------------------------------------
DATA & OUTPUT FOLDERS
--------------------------------------------------------------------------------
* Output/
  Stores all your generated PNG images. You can change the output directory
  anytime from the "Options" menu.

* MetaData/metadata.db
  A single SQLite database that stores prompts and generation settings for
  your gallery images (created in the install folder on Windows, or next to
  the .AppImage file on Linux).


--------------------------------------------------------------------------------
CREDITS
--------------------------------------------------------------------------------
* Inference Backend: stable-diffusion.cpp (https://github.com/leejet/stable-diffusion.cpp)
* Interface: Python & PySide6