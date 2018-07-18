# Welcome to the Vulkan-Headers wiki.  Don't get carried away.  

## Instructions for Integrating Vulkan Header Updates:

Note: The complete set of header update changes should be squashed into a single commit

### Copy new Vulkan-Docs file changes into the Vulkan-Headers repository
Check out the [Khronos Vulkan-Docs repository](https://github.com/KhronosGroup/Vulkan-Docs), or switch to the Master branch and update
* Copy all Vulkan Header files from `Vulkan-Docs\include\vulkan` directory to `Vulkan-Headers\include\vulkan` directory
* Copy the following files from the Vulkan-Docs\xml directory to `Vulkan-Headers\registry`:
  * `cgeneratory.py`
  * `generator.py`
  * `genvk.py`
  * `reg.py`
  * `vk.xml`
* Build and update `validusage.json`:
  * In the [Vulkan-Docs repository](https://github.com/KhronosGroup/Vulkan-Docs), build `validusage.json` -- in the root Vulkan-Docs directory, run `./makeAllExts validusage` (on Linux)
  * Copy the new `validusage.json` file to the `Vulkan-Headers\registry` directory
* Build and update `Vulkan.hpp`:
  * Clone the [Vulkan-Hpp repository](https://github.com/KhronosGroup/Vulkan-Hpp.git)
  * Update submodules by running `git submodule update --init --recursive`
  * Build the project using cmake and the native build system, i.e., `cmake -H. -Bbuild` and then `make` (Linux) or `'mkdir build; cd build; cmake -G "Visual Studio 15 Win64" ..` for Windows, followed by opening the solution and building in MSVC
  * Run the resultant executable `VulkanHppGenerator.exe` with one argument, which is the path to the new, updated copy of vk.xml
  * The output should be generated in `Vulkan-Hpp/vulkan/vulkan.hpp`. If there are build errors or run-time issues these will need to be resolved before continuing
  * If necessary, reset vulkan.hpp file to use Unix-style line endings
  * Copy `vulkan.hpp` into the `Vulkan-Headers\include\vulkan` directory

