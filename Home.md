# Integrating Vulkan Header Updates

**Note**: The complete set of header update changes should be squashed into a single commit

## Copy new Vulkan-Docs file changes into the Vulkan-Headers repository

Check out the [Khronos Vulkan-Docs repository](https://github.com/KhronosGroup/Vulkan-Docs), or switch to the Master branch and update

### 1. Copy all Vulkan header files from `Vulkan-Docs\include\vulkan` to `Vulkan-Headers\include\vulkan`

### 2. Copy the following files from `Vulkan-Docs\xml` to `Vulkan-Headers\registry`

* `cgenerator.py`
* `generator.py`
* `genvk.py`
* `reg.py`
* `vk.xml`

#### Note: `genvk.py` changes must be propagated to relevant repos

The [Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader), [Vulkan-Tools](https://github.com/KhronosGroup/Vulkan-Tools), [Vulkan-ValidationLayers](https://github.com/KhronosGroup/Vulkan-ValidationLayers), and [LunarG/VulkanTools](https://github.com/LunarG/VulkanTools) repositories contain differing flavors of the `genvk.py` script. When performing a Vulkan header update, any changes to `genvk.py` must be incorporated into each repository's version of this script.

### 3. Build and update `validusage.json`
  
1. In the [Vulkan-Docs](https://github.com/KhronosGroup/Vulkan-Docs) repository, build `validusage.json` -- in the root Vulkan-Docs directory, run `./makeAllExts validusage` (on Linux)
2. Copy the new `validusage.json` file to the `Vulkan-Headers\registry` directory

### 4. Build and update `vulkan.hpp`

1. Clone the [Vulkan-Hpp repository](https://github.com/KhronosGroup/Vulkan-Hpp.git)
2. Update submodules by running `git submodule update --init --recursive`
3. Build the project using cmake and the native build system:
    * For Linux:
      ```bash
      cmake -H. -Bbuild
      make
      ```
    * For Windows:
      ```bash
      mkdir build; cd build;
      cmake -G "Visual Studio 15 Win64" ..
      ```
      Followed by opening the solution and building in MSVC.
4. Run the resultant executable `VulkanHppGenerator.exe` with one argument, which is the path to the new, updated copy of `vk.xml`
    * The output should be generated in `Vulkan-Hpp/vulkan/vulkan.hpp`. If there are build errors or run-time issues these will need to be resolved before continuing.
    * If necessary, reset `vulkan.hpp` file to use Unix-style line endings
5. Copy `vulkan.hpp` into the `Vulkan-Headers\include\vulkan` directory

