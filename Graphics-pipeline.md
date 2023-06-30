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


