# Overview

The Aphrodite API is a set of abstract interfaces that represent implementations of several lower level concepts. The following APIs are available:

* [[Core]] - Controls game flow ,inputs, layer system, application, window, etc.
* [[Debug]] - Benchmark, logging system and asset system
* [[Renderer]] - Rendering (platform dependant) 
* [[ImGui]] - For UI drawing. 
* [[Math]] - mathematics function for computing matrix and vector
* [[Events]] - Inputs and Window event handling (platform dependant)
* [[ECS System]] - Entity Component System
  * [[Scene]] - ...
  * [[Component]] - ... 
  * [[Entity]] - ...

* [[Utils]] - Some useful function
* [[Platform]] - Platform features, such as windows, linux, opengl, vulkan (platform dependant) 