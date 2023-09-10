-   **Download and Export unitypackage (Recommended)**
    1. Donwload and unzip. Choose the tagged version for stable.
    2. Open this Unity project (in 2021.3+).
    3. Export the package with `Tools/Export UnityPackage`. This excludes unnecessary assets.
    4. Then you can import this to your project.

-   **Download as embedded package**

    1. Download and unzip. Choose the tagged version for stable.
    2. Copy the folder `../Packages/studio.physalia.flexi/` to your project.

    - Note any package that appears under your project’s `Packages` folder is embedded in that project. See [Embedded dependencies](https://docs.unity3d.com/Manual/upm-embed.html)
    
-   **Using Git URL (`manifest.json`) (Not recommended)**

    - See [Git dependencies](https://docs.unity3d.com/Manual/upm-git.html)
    - Note that you need to have Git installed in your system. The embedded Git, like Fork or SourceTree use as default, is not considered in the system.
    - This method is sufficient for reference and learning. It's not good for production, because not every member have Git installed in their system.
    
    ```
    {
      "dependencies": {
        "studio.physalia.flexi": "https://github.com/PhysaliaStudio/Flexi.git?path=/Packages/studio.physalia.flexi#v0.10.0"
      }
    }
    ```
