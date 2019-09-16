# Integrating Vulkan Header Updates

- This guide assumes the [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers), [Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader), [Vulkan-Tools](https://github.com/KhronosGroup/Vulkan-Tools), [Vulkan-ValidationLayers](https://github.com/KhronosGroup/Vulkan-ValidationLayers), [LunarG/VulkanSamples](https://github.com/LunarG/VulkanSamples), and [LunarG/VulkanTools](https://github.com/LunarG/VulkanTools) repositories have been cloned to a known directory on the system. If necessary, see the `BUILD.md` file in each repository for information on how to clone and build the projects.
- If build issues exist at any point in the Vulkan header integration process, propose a fix by creating a pull request or creating an issue in the relevant repository

## Clone and build the [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers)

The first step of integrating Vulkan header updates is to checkout and build the desired Vulkan-Headers commit—typically this is the latest tagged release.

## Pull and build the dependent repositories

### Update the [Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader), [Vulkan-ValidationLayers](https://github.com/KhronosGroup/Vulkan-ValidationLayers), and [Vulkan-Tools](https://github.com/KhronosGroup/Vulkan-Tools) known-good files

**Note**: The recommended order for updating the repositories: 1. Vulkan-Loader, 2. Vulkan-ValidationLayers, 3. Vulkan-Tools, 4. the LunarG repositories when applicable (see the [update LunarG known-good section](#TODO Fill out link here) below for more information).

#### 1. Checkout and pull the `master` branch

Navigate to the directory of the project of interest and checkout the `master` branch. Pull in the most recent commits.

#### 2. Generate new source files using `scripts/generate_source.py`

Using your favorite command prompt, navigate to the `scripts` directory and run the `generate_source.py` script. This script requires the specification of the location of the `Vulkan-Headers/registry` directory on the system. An example of how to run this script:
```
./generate_source.py ../../Vulkan-Headers/registry/
```

#### 3. Build the project

Build the project, referring to the `BUILD.md` file in the directory if necessary.

#### 4. Test the build

  - To test the Vulkan-Loader build, run the loader tests (`run_all_tests.sh`) found in the `build/tests` directory. Information on how to build and run the tests can be found in the [Vulkan-Loader `BUILD.md`](https://github.com/KhronosGroup/Vulkan-Loader/blob/master/BUILD.md) file. **Note**: The `VK_LAYER_PATH` environment variable must be set to point at the layers found in `Vulkan-Loader/build/tests/layers` when running the loader tests.
  
  - To test the Vulkan-ValidationLayers build, run the validation layers tests (`run_all_tests.sh`) found in the `build/tests` directory. Information on how to build and run the tests can be found in the [Vulkan-ValidationLayers `BUILD.md`](https://github.com/KhronosGroup/Vulkan-ValidationLayers/blob/master/BUILD.md) file.
  
  - To test the Vulkan-Tools build, run `vkcube` and verify `vulkaninfo` produces reasonable output. More information on how to use `vulkaninfo` can be found [here](https://github.com/KhronosGroup/Vulkan-Tools/blob/master/vulkaninfo/vulkaninfo.md).

#### 5. Update the known-good files

Every repository contains a `scripts/known_good.json` file which contains information about the known good commits for each dependent repository. Some repositories require an additional known-good file to be updated for Android builds and are specified below. Known-good updates require updating only the "commit" values of the relevant JSON objects. Using an existing tag for this value is preferred over using a full commit id. If a tag does not exist, typically the most recent commit on `master` is chosen for updating the known good. **Note**: Do not change commit values for repositories not listed below unless an update is absolutely required.

  - Vulkan-Loader: Update requires specifying a new `Vulkan-Headers` commit in `scripts/known_good.json`

  - Vulkan-ValidationLayers: Update requires specifying new `Vulkan-Headers`, `Vulkan-Loader`, `Vulkan-Tools`, and `LunarG/VulkanTools` commits in `scripts/known_good.json`. Additionally, new `Vulkan-Headers` and `Vulkan-Tools` commits must be specified in the `build-android/known_good.json` file.

  - Vulkan-Tools: Update requires specifying new `Vulkan-Headers` and `Vulkan-Loader` commits in `scripts/known_good.json`. Additionally, a new `Vulkan-Headers` commit must be specified in the `vulkan-headers_revision_android` file.

#### 6. Commit changes

#### 7. Create a pull request in the relevant repository

#### 8. Tag the known-good commit


### Update the LunarG/VulkanTools and LunarG/VulkanSamples known-good files