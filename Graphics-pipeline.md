### Graphics Pipeline?
정점과 텍스쳐를 렌더타겟에 표현하기 위한 모든 sequence 의 집합

### Stages
- Input Assembler
유저가 작성한 buffer 로 부터 vertex data를 모으는 과정. Index buffer를 포함할 수 있음

- Vertex Shader
모든 vertex에 대해 수행됨. 일반적으로 model space 에서 screen space 로  transform  되는 과정
Vertex data 를 다음  pipeline 에 넘겨주기도 함

- Tesselation shaders
Mesh의 quality 를 높이기 위해 geometry 를 쪼개는 과정. 가까운 물체의 표면 처리 등에 사용됨

- Geometry shader
각각의 primitive(point, line, triangle) 에 대해 수행되는 과정.
일부를 삭제하거나 primitive 를 증폭 시킬 수 있음.
Tesselation shader와 비슷하나 좀 더 유연함. 일반적으로 잘 사용하지 않음(? 과거 기준)

- Rasterization
Primitive  를  fragment(frame buffer 를 구성하는 픽셀) 로 쪼개는 과정
화면밖의 것은 잘라버리고, vertex 사이에는 보간작업을 함
Depth testing에 의해 가져진것도 잘라버림

- Fragment shader
각각의  fragment  에 대해 수행됨 
어떤 framebuffer에 어떤 색/depth 값 으로 채워질지를 결정
보간된 vertex shader 의 값과 매칭되도록 보간된 texture  좌표나 light normal 등이 포함됨

- Color blending 
Framebuffer 의 동일한 pixel 로 맵핑 하려고 하는 fragment 들을 블렌딩 한다.
Over write/ add / blend 등등이 가능


### Fixed-function stage
Input assembler, Rasterization, Color blending
파라미터로 약간의 동작 변경 가능하나 작동하는 방식은 미리 정의되어 있음

### Programmable stage
원하는 동작을 위해 code 를 작성해서 실행시킬 수 있음
여러 program 들은 병렬적으로 동작할 수 있음

### glBlendFunc?
기존의 API는  glBlendFunc() 같은 함수로 동작을 바로바로 바꿀 수 있었지만 Vulkan 은 안됨. 기본적으로 immutable!
Blend 동작 변경이나 shader 변경, bind된 framebuffer 변경 등을 위해서는 pipeline  을 처음부터 다시 재생성 해야 함
즉 렌더링 하려는 모든 조합에 대해 pipeline을 생성해 두어야 한다는 말임
하지만 이를 통해 driver는 최적화 여지가 많아지는 이점이 있음

### Optional shader
Tesselation, Geometry, Fragment shader등을 아예 disable  도 가능

## Shader Modules
### Overiview
OpenGL의 human-readable 포맷과는 다르게 SPIR-V는 byte code 로 작성
왜? Shader code 를 Native code로 만들어주는 Compiler 가 단순해짐. 
따라서 vendor 에 따라 동작이 달라질 가능성이 적음.

GLSL -> SPIR-V 로 바꿔주는 vendor-independent 한 컴파일러(glslangValidator.exe)를 제공함
Pre-compile / runtime compile 가능하지만 당연히 pre-compile 추천

### Vertex shader
모든 vertex 에 대해 수행되는 동작
Input : World 좌표계에서의 정점 위치, color, texture 좌표, 법선 좌표 등
Output : Normalized 된 좌표에서의 최종 위치
Passing (Fragment shader로 전달): Color, Texture 좌표 

Y가 역전된 좌표계를 가짐

//좌표계 그림
//삼각형

`#version 450
#extension GL_ARB_seperate_shader_objects : enable

Out gl_PerVertex {
    Vec4 gl_Position;
};

Vec2 positions[3] = vec2[] (
Vec2(0.0, -0.5),
Vec2(0.5, 0.5),
Vec2(-0.5, 0.5)
);

Void main() {
   gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
}
`
gl_Position 이 output
gl_VertexIndex가 input

### Fragment shader
Color에 대해 built-in variable이 없음. 직접 명시해 주어야 함

빨간색만
`#version 450
#extension GL_ARB_seperate_shader_objects : enable

layout(location = 0) out vec4 outColor;

Void main() {
outColor = vec4(1.0, 0.0, 0.0, 1.0); 
}`

Vertex 별 다른색
- Vertex shader
`vec3 colors[3] = vec3[](
Vec3(1.0, 0.0, 0.0),
Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 0.0, 1.0));

Layout(location = 0) out vec3 fragColor;

Void main(){
Gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
FragColor = colors[gl_VertexIndex];`

- Frag shader
`layout(location = 0) in vec3 fragColor;

Void main() {
OutColor = vec4(fragColor, 1.0);
}` 

Input의 이름은 같지 않아도 됨. Location 으로 연결될 것


### Shader stage creation
VkShaderModule 은 생성하였다고 가정.
VkShaderModule 은 그냥  bytecode buffer 를 가진 dump wrapper일 뿐이다.
이를 pipeline과 연결해 주는게 VkPipelineShaderStageCreateInfo 

//Vertex,fragment info 만드는 방법



## Fixed Functions
GL 에는  default 값이 있었지만 지금은 없어서 직접 모두 명시해야 함. Ex) viewport size, blend option

### Vertex input
Vertex shader 로 들어가는 vertex data 의 format 기술
- Bindings 
- Attribute descriptions 


### Color blending
VkPipelineColorBlendStateCreateInfo 를 사용하게 되면 모든 FB에 적용됨
logicOpEnable를 VK_TRUE로 하게되면 logicOp에 설정한대로 블렌딩이 됨
이 경우 모든 Attachment 의 속성들은 disable 됨

### Dynamic state
viewport size, line width, blend constant 등 렌더타임에 실시간으로 변경 가능한 값들을 명시 

### Pipeline Layout
uniform, push constant 값을 설정

## RenderPass
buffer attachment 관리. color/depth, stencil 등
subpass 는 언제쓰나?
subpass.pColorAttachments에 들어간 array는 fragment shader에서 직접 index 로 쓰인다.
outColor 가 된단말.
1. attachment 만들기
2. 1을 ref하는. subpass 만들기
3. renderpass 만들기

## Conclusion
base pipeline 은 parent. 거기서 일부만 다른것 derivation 가능
여러 pipeline 한번에 생성 가능
VkPipelineCache 로 data 를 store/reuse 가능. pipeline 생성 시간 줄임


## Framebuffer
attachment는 생성했지만 실제 FB는 없음. FB는 VkImageView를 ref 함
swapchain의 버퍼 갯수만큼 FB를 생성해야 함. 
pipeline 생성후에 생성함 왜? 그냥 swap chain 생성할 때 하면 안되나? 
attachment 랑 붙어야 해서? 
attachment, renderpass, swap chain, frame buffer 의 관계? 
https://vulkan.lunarg.com/doc/view/latest/windows/tutorial/html/12-init_frame_buffers.html
https://www.saschawillems.de/blog/2018/07/19/vulkan-input-attachments-and-sub-passes/
