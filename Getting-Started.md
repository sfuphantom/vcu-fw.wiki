# Welcome to the vcu-fw wiki!

## Please follow the instructions listed below to be able to contribute to this repository. 

1. Always clone _develop_ branch, **NOT** _master_.
 
Reason: The _develop_ branch has a single project with **Build Configurations** set up for both VCU & the Launchpad, allowing you to clone a single repository, add new code to the project and build for two different target configurations. Follow Step 2 to select the desired Build Configuration settings to be used for your target configuration. 

2. To select the desired Build Configuration: 

If you've successfully cloned the _develop_ branch, imported the project to CCS, your CCS window should like the following screenshot: 
![image](https://user-images.githubusercontent.com/33042545/88491083-1cc40680-cf55-11ea-8c20-a9407a157aa8.png)

Notice in the Project Explorer window, next to the project name, inside first [] it says "Active - Debug" -> This indicates the Build Configuration that will be used for this project when you try to build the project. This is the default build configurations that will be applied to the project. 

Building with the "Debug" configuration, the project will not build successfully as the compiler and linker will not know which of the files in the following screenshot to use, you can only build an executable file (.out -> the final binary output file that is flashed to the device) for a single target at a time. 

![image](https://user-images.githubusercontent.com/33042545/88491429-8c3af580-cf57-11ea-8ce9-306b786ff0a6.png)

The VCU and the launchpad are two different targets and have different architectures (although they belong to the same family of MCUs). 

Therefore, to select the correct build configuration for your target, following the steps in the screenshots below: 

![image](https://user-images.githubusercontent.com/33042545/88491585-8eea1a80-cf58-11ea-8151-6c1c02cec2b3.png)

* If you're using a Launchpad as your target, select "BuildConfig_Launchpad-1224" as your Active Build Configuration. 
* If you're using a VCU as your target, select "BuildConfig_VCU-REV2" as your Active Build Configuration.

With "BuildConfig_Launchpad-1224" set as your Active Build Configuration, CCS IDE will exclude any VCU specific files (Halcogen generated files and the board_hardware.h of VCU) that are in the project from build process, as shown below. 

![image](https://user-images.githubusercontent.com/33042545/88491663-5f87dd80-cf59-11ea-9228-2fb16142e284.png)

Same thing happens when you select "BuildConfig_VCU-REV2" as your Active Build Configuration, CCS IDE will exclude. Launchpad specific files that are in the project from build process. 

Now you can begin adding code to the project and build for your target, either VCU or the Launchpad 1224. 
 
