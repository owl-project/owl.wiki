Welcome to the OWL Wiki - this page for now is mostly to explain how different concepts in OWL work, usually based on questions users had.

OWL is a convenience/productivity-oriented library on top of OptiX 7.x, and aims at making it easier to write OptiX programs
by taking over responsibility for some of the more challenging topics like efficient host/device communication,
textures, launch parameters, acceleration structure construction, multi-device rendering, etc, thus allowing 
the user focus on what he *should* be focussing on (the RTX closest-hit, any-hit, ray-gen, etc programs that implement
the actual ray tracer he or she wants to write).

For an overview over what OWL is, please see this overview page of [What is OWL?](https://github.com/owl-project/owl/wiki/What-is-OWL%3F)
 
Table of Contents:
- [What is OWL?](https://github.com/owl-project/owl/wiki/What-is-OWL%3F)
- [An Introduction to OWL Variables](https://github.com/owl-project/owl/wiki/Intro-to-OWL-Variables)
- [OWL Launch Parameters - What they are, and how to use them](https://github.com/owl-project/owl/wiki/Launch-Parameters)
- [Advanced OWL Usage / OWL for Black-Belts](https://github.com/owl-project/owl/wiki/OWL-for-Blackbelts:-CUDA-Interop-and-Asynch-Launches)

Other Resources:
- If you do not yet know what ray tracing is (as in "at all"): An excellent primer can be found in Pete Shirley's [Ray Tracing in one Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html) series. You may also like the ["Ray Tracing Essentials" series on the NVidia developers page](https://developer.nvidia.com/rtx/raytracing#essentials)
- If you know what ray tracing is, but have no idea what hardware accelerated ray tracing, RTX technology, or the ray tracing pipeline is, you might want to have a look at [Ray Tracing Essentials/Ray Tracing Hardware](https://news.developer.nvidia.com/ray-tracing-essentials-part-3-ray-tracing-hardware/) and/or [Ray Tracing Essentials/The Ray Tracing Pipeline](https://news.developer.nvidia.com/ray-tracing-essentials-part-4-the-ray-tracing-pipeline/)
- If you want to know more about what happens behind the scenes in OWL (e.g., how acceleration structures or the shader binding table are built), there
is some detailed information in our [Siggraph 2019/2020 OptiX 7 Siggraph courses](https://github.com/ingowald/optix7course). Note however that the samples built in this course become _much_ simpler if you use OWL - in fact, there is [a version of this course in the OWL samples ](https://github.com/owl-project/owl/tree/master/samples/advanced/optix7course)