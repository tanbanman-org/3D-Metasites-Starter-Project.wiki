<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-6.png" width="256">

You would need to prepare the game build for upload, adhering to the following guidelines. In addition, the upload process is automated so ensure the folders are structured as described.

# Starter Project

It is highly recommended to use the [starter project](https://github.com/80lv/3D-Metasites-Starter-Project/wiki/3D-Metasites-Starter-Project) provided to ensure maximum compatibility with our servers and user experience consistency. It comes bundled with two types of players, a basic HUD, control scheme and basic interaction, so you can focus on your scene.

> [!NOTE]
> In case you already have a completed project, it is still possible to include content from this project if you so wish. Check out the [relevant section in the wiki](https://github.com/80lv/3D-Metasites-Starter-Project/wiki/3D-Metasites-Starter-Project#existing-project).

# Build

> [!WARNING]
> **Should be created in Unreal Engine 5.3 or 5.4 only.** Read more [here](https://github.com/80lv/3D-Metasites-Starter-Project/wiki/3D-Metasites-Starter-Project#setup).

1. .EXE build for 64-bit Windows, supporting full screen mode. Ensure it’s a **“Shipping”** build (and not “Development” etc.)

> <img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-7.png" width="600">
>
> 1. How to create an .exe file: https://www.youtube.com/watch?v=BLXhZTK4HkY&ab_channel=UnrealEngine5Tutorials
> 2. More settings: https://docs.unrealengine.com/5.1/en-US/packaging-unreal-engine-projects/
> 3. Windows SDK errors (if any): https://www.youtube.com/watch?v=EoIdyhjW9e0&ab_channel=UnrealEngine5Tutorials

2. The build should include all third-party dependencies/plugins etc. that your project uses.
3. In **Edit > Plugins**, ensure you’ve disabled any plugins your project doesn’t use. This will help make your build lighter. Look out for:
    1. Android/VR/iOS related plugins
    2. Networking related plugins (“network”, “online”, “TCP”, “UDP”)
    3. Programming related integrations (“Visual Studio”, “CLion”, “Python”, “integration”)
    4. Analytics related plugins
    5. Go through the categories in the left sidebar.
> [!IMPORTANT]
> If you disable any plugins, restart your project and create a build to ensure everything still works well. If something is broken, re-enable some plugin(s) you disabled and try again.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-1.png" width="800">

Once you’ve tested your build and are happy with it, please note that by default, the build .EXE will be contained in a folder named “Windows”. Example:

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-2.png" width="800">

Rename this folder from “Windows” to “Build”.

# Artist and Project Info

> [!WARNING]
> All images here should be png or jpg, or they will get ignored by the upload process.

1. In a file named “Details.txt”, the title and description _(max 200 characters)_ of the project, the artist’s name and website.
2. Artist logo image - 100x100 png or jpg
3. 4-6 screenshots - 1920x1080 (16:9, png or jpg). Put them in a folder named “Screenshots”.
4. Page background image - 3840x2160 (16:9, png or jpg)
5. (Optional) Video - 16:9 webm. Put it in a folder named “Video”.

All these files and folders should be inside a folder named “Media”. Example:

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-3.png" width="800">

# Final Folder

At the end, the final shareable zip should contain 2 folders:
1. “Build” folder
2. “Media” folder

Zip this entire folder and prepare a download link.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-4.png" width="800">

# Upload Process

Phew! Now you are ready to upload!
1. Make sure the build .EXE works on your machine
2. Head over to https://80.lv/cloud-experience
3. Fill out the form.
4. Sit back and relax, we’ll get back to you!

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-5.png" width="800">

# Legal Agreement

Once we receive your submission, you will receive a legal agreement from us. You need to sign it and send it to us so we can begin uploading your work to the cloud.

# Optimization Tips

It is important to keep the executable size as small as possible to crank out the maximum performance from the cloud. Bonus, it helps you quickly iterate builds and iron out issues.

1. Here are some useful recommendations from Unreal staff itself: https://dev.epicgames.com/community/learning/courses/eER/unreal-engine-technical-guide-to-linear-content-creation-production/4G4r/unreal-engine-optimizations
2. The “Size Map” and “Reference Viewer” utilities can help you quickly reach and identify large assets and modify them, or remove them entirely if not being used.
    1. Size Map: https://dev.epicgames.com/community/learning/courses/zRn/working-with-assets-in-unreal-engine/r4y7/unreal-engine-size-map
    2. Reference Viewer: https://dev.epicgames.com/community/learning/courses/zRn/working-with-assets-in-unreal-engine/b8Ln/unreal-engine-reference-viewer

    > [!NOTE]
    > Packaging your game does already remove assets not being used in your level. However, these tools are still a good way to get an early warning of large and potentially useless assets.

3. Another way to reduce the build size is to “migrate” your final levels to a blank project. This way, assets used only by old, unused levels get stripped out. https://forums.unrealengine.com/t/how-to-include-only-used-assets-in-your-package/278247
4. (ADVANCED ONLY) Unreal boasts of a huge array of tools to help us monitor (profile) the performance of our project. The full list can be found here: https://docs.unrealengine.com/4.27/en-US/TestingAndOptimization/PerformanceAndProfiling/

**Thank you from the team at 80 Level.
 You can reach out to [dev@80.lv](mailto:dev@80.lv) if you have questions.**

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/guidelines-6.png" width="256">