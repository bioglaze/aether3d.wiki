# Aether3D Game Engine
### by [Timo Wiren](http://twiren.kapsi.fi)

This is a reboot of [Aether3D](http://twiren.kapsi.fi/aether3d.html) game engine. API Documentation: http://twiren.kapsi.fi/doc_v0.5.5/html/

## Loading shaders

`    Shader shader;`

    shader.Load( FileSystem::FileContents( "unlit.vsh" ), FileSystem::FileContents( "unlit.fsh" ), "unlitVert", "unlitFrag", FileSystem::FileContents("unlit.hlsl"), FileSystem::FileContents( "unlit.hlsl" ), FileSystem::FileContents("unlit_vert.spv"), FileSystem::FileContents("unlit_frag.spv") );

Shader source code is loaded from file system objects that can be filled from files, .pak files or data. Because the renderer supports OpenGL, Vulkan, Metal and D3D12, there are parameters for all shading languages. If you don't want to support a particular language, just provide an empty string for FileContents. In case of Metal, shaders should be put into your Xcode project and `Shader::Load` is given a vertex and fragment shader's name.