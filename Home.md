## **Vulkan documentation**

* https://vkguide.dev/docs/chapter-2/pipeline_walkthrough/
* https://vulkan-tutorial.com/Drawing_a_triangle/Setup/Physical_devices_and_queue_families
* https://www.reddit.com/r/vulkan/comments/zscu63/confused_about_render_pass_operations/
* https://developer.nvidia.com/vulkan-memory-management
* https://zeux.io/2020/02/27/writing-an-efficient-vulkan-renderer/
* https://logins.github.io/graphics/2021/05/31/RenderGraphs.html
* https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator
* https://stackoverflow.com/questions/36944492/vulkans-vkallocationcallbacks-implemented-with-malloc-free
* **(videos)** [Vulkan (c++) Game Engine Tutorials](https://www.youtube.com/watch?v=Y9U9IE0gVHA&list=PL8327DO66nu9qYVKLDmdLW_84-yE4auCR)
* **(videos)** [Vulkan API Discussion](https://www.youtube.com/watch?v=gZ9lSzI_Geg&list=PLNhdAzzsGnqPLeu7Doln4cFrpq-P_ZKsh)

**Texture Arrays**

* http://kylehalladay.com/blog/tutorial/vulkan/2018/01/28/Textue-Arrays-Vulkan.html
* https://github.com/khalladay/VulkanDemoProjects/blob/master/VulkanDemoProjects/TextureArrays/main.cpp

**StorageBuffers**

* https://vkguide.dev/docs/chapter-4/storage_buffers/
* https://www.khronos.org/opengl/wiki/Shader_Storage_Buffer_Object
* **(video)** [Vulkan with C++ 20: Storage Buffers](https://www.youtube.com/watch?v=ru1Fr3X13JA)

**Shader compilation/reflection**

* https://stackoverflow.com/questions/38234986/how-to-use-glslang
* https://www.reddit.com/r/vulkan/comments/10tpf6c/shaderc_takes_so_much_to_run/

**Descriptors**

* https://www.reddit.com/r/vulkan/comments/153gi6m/stuck_on_how_to_abstract_descriptor_setspools/
* https://dev.to/gasim/implementing-bindless-design-in-vulkan-34no
* https://www.reddit.com/r/vulkan/comments/yofneg/how_to_properly_manager_descriptor_pools_and_sets/
* https://vulkan-tutorial.com/Uniform_buffers/Descriptor_layout_and_buffer
* https://vulkan-tutorial.com/en/Uniform_buffers/Descriptor_pool_and_sets

## **Memory optimizations**

**Entity-Component System**

* https://austinmorlan.com/posts/entity_component_system/
* https://pvigier.github.io/2019/07/07/entity-component-system-part1.html
* https://devlog.hexops.com/2022/lets-build-ecs-part-1/
* https://david-delassus.medium.com/a-short-introduction-to-entity-component-system-in-c-with-entt-330b7def345b

**Octree**

* https://www.gamedev.net/articles/programming/general-and-gameplay-programming/introduction-to-octrees-r3529/
* https://www.researchgate.net/publication/331761994_Quadtrees_on_the_GPU

**Scene Graph**

* https://jamiekuppens.com/posts/wtf-is-a-scene-graph/
* https://www.openusd.org/release/index.html
* https://remedy-entertainment.github.io/USDBook/

**Garbage Collector**

* http://dmitrysoshnikov.com/compilers/writing-a-mark-sweep-garbage-collector/#exposed-pointers-semantics

## **Physics Based Renderer, Cameras, etc**

**Renderer**

* https://www.pbr-book.org/3ed-2018/contents

**Global Illumination**

* **(article)** [Raytracing Fast Voxel Traversal Algo](https://github.com/cgyurgyik/fast-voxel-traversal-algorithm/blob/master/overview/FastVoxelTraversalOverview.md)
* **(video)** [Radiance Caching for Real-Time Global Illumination](https://www.youtube.com/watch?v=2GYXuM10riw)

**Cameras and lenses**

* https://www.gamedev.net/forums/topic/691485-physically-based-camera-library/
* https://paulbourke.net/miscellaneous/lens/
* https://docs.unity3d.com/Manual/PhysicalCameras.html
* https://docs.unity3d.com/Manual/class-Camera.html
* https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/PostProcessEffects/DepthOfField/CinematicDOFMethods/
* https://docs.panda3d.org/1.10/cpp/programming/camera-control/perspective-lenses
* https://www.unrealengine.com/en-US/tech-blog/how-epic-games-is-handling-auto-exposure-in-4-25

**Lights**

* **Materials** https://learnopengl.com/Lighting/Materials
* **Multiple lights** https://learnopengl.com/Lighting/Multiple-lights
* **Diffuse lighting** https://www.youtube.com/watch?v=e-lnyzN2wrM
* **Spot lights** https://www.youtube.com/watch?v=MAJqiDll0a8
* **Basic lighting and materials** https://www.youtube.com/watch?v=YnBhJbQZLuE
* **Energy conservation** https://www.rorydriscoll.com/2009/01/25/energy-conservation-in-games/
* **Tone Mapping** https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/
* **Screen Space Shadows** https://www.bendstudio.com/blog/inside-bend-screen-space-shadows

**Terrain generation**

* **(videos)** [Terrain Rendering](https://www.youtube.com/watch?v=4Rbk6xRzs6g&list=PLA0dXqQjCx0S9qG5dWLsheiCJV-_eLUM0)
* **(video)** [Minecraft terrain generation in a nutshell](https://www.youtube.com/watch?v=CSa5O6knuwI&list=PLLjYv63HkJJ5bMpaqiX-OThbXLvxcFWJP&index=56)

**Sky**

* [Eric Bruneton's Precomputed Atmospheric Scattering](https://hal.science/inria-00288758/en/)
* [Hillaire's Physically Based and Scalable Atmospheres](https://www.youtube.com/watch?v=SW30QX1wxTY)
* https://www.shadertoy.com/view/llSSDR
* https://www.youtube.com/watch?v=13eZpto-94Y

**Fog**

* https://blog.demofox.org/2020/05/10/ray-marching-fog-with-blue-noise/

**Exponential Shadow Maps**

* https://jankautz.com/publications/esm_gi08.pdf

**Meshes**

* https://medium.com/@oscarsc/four-ways-to-create-a-mesh-for-a-sphere-d7956b825db4
* https://danielsieger.com/blog/2021/03/27/generating-spheres.html

## **Multi-threading**

* https://vkguide.dev/docs/extra-chapter/multithreading/
* https://chrizog.com/cpp-thread-synchronization
* **Doom 3 BFG Multi-threading source code analysis** https://fabiensanglard.net/doom3_bfg/threading.php
* **Parallelizing the Naughty Dog Engine** https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine
* **Multithreading the Entire Destiny Engine** https://www.youtube.com/watch?v=v2Q_zHG3vqg
* **Destiny's Multithreaded Rendering Architecture** https://www.youtube.com/watch?v=0nTDFLMLX9k
* **Multithreading the Entire Destiny Engine** https://www.youtube.com/watch?v=v2Q_zHG3vqg
* https://gamedev.stackexchange.com/questions/139098/would-i-need-to-develop-a-multi-threaded-game-or-will-a-single-thread-suffice

## **Entity/Ressources streaming**

* https://web.archive.org/web/20160315045908/http://scottbilas.com/files/2003/gdc_san_jose/continuous_world_paper.pdf
* https://www.gamedevs.org/uploads/the-continuous-world-of-dungeon-siege.pdf
* https://www.gamedev.net/forums/topic/645335-resource-and-level-streaming/5076997/
* https://gamedev.stackexchange.com/questions/47787/rpg-3d-open-world-map-entity-loading-streaming
* **Real-time compression** https://developer.download.nvidia.com/whitepapers/2007/Real-Time-YCoCg-DXT-Compression/Real-Time%20YCoCg-DXT%20Compression.pdf

## **Scripting in Lua, C#**

* **Lua** http://gamedevgeek.com/tutorials/calling-c-functions-from-lua/
* **C#** https://medium.com/@lewiscomstive/how-to-embed-c-scripting-into-your-c-application-782b2e57245a

## **Audio**

* **Wwise** https://www.audiokinetic.com/fr/products/wwise/
* **Fmod** https://www.fmod.com/
* **OpenAL**
  * https://github.com/kcat/openal-soft
  * https://loulou.developpez.com/tutoriels/openal/premiers-pas/

## **Assets Packaging**

* http://archive.gamedev.net/archive/reference/programming/features/pak/
* https://simoncoenen.com/blog/programming/PakFiles

## **Reflection**

* https://stackoverflow.com/questions/74103004/how-unreal-engine-implements-uproperty-macro
* https://docs.unrealengine.com/4.26/en-US/ProductionPipelines/BuildTools/UnrealHeaderTool/
* https://docs.unrealengine.com/4.26/en-US/ProgrammingAndScripting/ProgrammingWithCPP/CPPProgrammingQuickStart/

## **Physics**

* **video** [Designing a Physics Engine in 5 minutes](https://www.youtube.com/watch?v=-_IspRG548E)
* **Car Physics** https://github.com/PanosK92/SpartanEngine/blob/master/runtime/Physics/Car.cpp#L59

## **Miscellaneous**

* **Custom UI** https://www.rfleury.com/p/ui-part-1-the-interaction-medium
* **JALI** https://jaliresearch.com/#tools for facial animations
* **SpeedTree** https://store.speedtree.com/ for realistic trees
* **Blink Video!** http://www.radgametools.com/bnkmain.htm for cinematic video compression
* **Oodle** http://www.radgametools.com/oodle.htm for data compression
* **Protocol Buffers** https://developers.google.com/protocol-buffers/docs/overview for networking
* **ImGui**
  * https://gamefromscratch.com/dear-imgui-1-80-released/
  * https://github.com/ocornut/imgui/issues/5110
  * https://github.com/ocornut/imgui/pull/914
  * https://gamefromscratch.com/dear-imgui-1-80-released/
* **RenderDoc** https://renderdoc.org/
* **Game States** http://gamedevgeek.com/tutorials/managing-game-states-in-c/
* **Skeletal animations**
  * **(videos)** [Skeletal Animation](https://www.youtube.com/watch?v=f3Cr8Yx3GGA&list=PLRIWtICgwaX2tKWCxdeB7Wv_rTET9JtWW)
  * **(video)** [Skeletal Animations with Assimp](https://www.youtube.com/watch?v=GZQkwx10p-8)

## **3D Models**

* https://sketchfab.com/3d-models/survival-guitar-backpack-799f8c4511f84fab8c3f12887f7e6b36
* https://www.unrealengine.com/marketplace/en-US/product/modular-ruins-c
* https://developer.nvidia.com/orca/amazon-lumberyard-bistro

## **Font rendering**
* https://terathon.com/blog/decade-slug.html
* https://jcgt.org/published/0006/02/02/

## **Honorable mentions**

* https://github.com/Gaukler/PlainRenderer/
* https://github.com/blurrypiano/littleVulkanEngine/
* https://github.com/QuollEngine/QuollEngine
* https://lisyarus.github.io/blog/
* https://enginearchitecture.realtimerendering.com/downloads/reac2023_modern_mobile_rendering_at_hypehype.pdf
* Alan Wake 2's tech https://www.remedygames.com/article/how-northlight-makes-alan-wake-2-shine
* GTA V's tech https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study/
* **(videos)** [REAC 2024](https://www.youtube.com/watch?v=ZwPogOhbNWw&list=PLAOytOz0HZbKTvk1jiAUsic_8rul8n7g9)

## **Tweets**

* https://x.com/ccallac7/status/1895114889284460581
* https://x.com/panoskarabelas1/status/1895105909136716108
* https://x.com/panoskarabelas1/status/1890465299180245369
* https://x.com/panoskarabelas1/status/1890272623281729558
* https://x.com/iquilezles/status/1888409333182218691
* https://x.com/panoskarabelas1/status/1886789166765158648
* https://x.com/SebAaltonen/status/1881962192729506103
* https://x.com/SebAaltonen/status/1881960274024128939
* https://x.com/panoskarabelas1/status/1880249301714235864
* https://x.com/panoskarabelas1/status/1877213338276393044
* https://x.com/panoskarabelas1/status/1877213228054311138
* https://x.com/panoskarabelas1/status/1877154173713527211
* https://x.com/lisyarus/status/1860979104750744005
* https://x.com/panoskarabelas1/status/1810839644021391601
* https://x.com/panoskarabelas1/status/1785875293837693400
* https://x.com/janhlousek/status/1784671383919661324
* https://x.com/defonten/status/1783426755165831394
* https://x.com/Friedemann_A/status/1759929332158386555
* https://x.com/Varaquilex/status/1758781755753123843
* https://x.com/lisyarus/status/1755253177681650079
* https://x.com/npatsiouras/status/1754824961854677126
* https://x.com/lisyarus/status/1740092527561380288
* https://x.com/lisyarus/status/1737582805050126747
* https://x.com/lisyarus/status/1737472405876932863
* https://x.com/KennyPirman/status/1737308854633767368
* https://x.com/m_schuetz/status/1731661047847637377
* https://x.com/SebAaltonen/status/1731326531492880804
* https://x.com/SebAaltonen/status/1731317041032770018
* https://x.com/BioGridGame/status/1727303417490821456
* https://x.com/SebAaltonen/status/1719973253412761606
* https://x.com/SebAaltonen/status/1712492641437335947
* https://x.com/SebAaltonen/status/1712494637162651923
* https://x.com/SebAaltonen/status/1712459053438210316
* https://x.com/panoskarabelas1/status/1717012801997156741
* https://x.com/panoskarabelas1/status/1711836088266899659