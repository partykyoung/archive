# What is WebGL and why use Three.js

## WebGL

- 웹 브라우저에서 GPU의 하드웨어 가속을 활용하여 2D 및 3D 그래픽을 렌더링할 수 있도록 지원하는 JavaScript API

### 특징

- 대부분의 현대 브라우저에서 지원한다.
- GPU(Graphics Processing Unit)를 활용하여 복잡한 그래픽을 효율적으로 처리할 수 있다.
  - GPU는 대량의 연산을 병렬로 처리하는 데 특화되어 있어 수많은 정점과 픽셀을 처리해야 하는 그래픽 렌더링에 유리하다.
- JavaScript를 통해 렌더링에 필요한 데이터와 명령을 전달하고, GPU에서 실행되는 Shader를 이용해 그래픽을 처리한다.

### 동작 원리

- WebGL은 GPU를 활용하여 3D 공간의 객체를 2D 화면에 표현한다.
- EX) 1,000개의 삼각형으로 구성된 3D 모델을 렌더링하는 경우

1. **Vertex(정점) 처리**
   - 삼각형 하나는 3개의 정점으로 구성된다.
   - 1,000개의 삼각형을 그리려면 총 3,000개의 정점 참조가 필요하다. (정점 데이터는 공유할 수 있다.)
   - GPU는 Vertex Shader를 실행하여 정점의 위치를 계산한다.
     - 모델의 위치, 회전, 크기 및 카메라 정보 등을 반영한다.
     - 이러한 좌표 변환에는 주로 Matrix(행렬)가 사용된다.
2. **Rasterization(래스터화)**
   - 변환된 정점들을 기반으로 삼각형을 구성한다.
   - 삼각형이 화면에서 차지하는 영역을 계산하고, 색상을 처리할 Fragment를 생성한다.
3. **Fragment 처리**
   - GPU는 Fragment Shader를 실행하여 각 Fragment의 색상을 계산한다.
     - 단색뿐 아니라 Texture, 조명 등의 정보를 활용할 수 있다.
     - EX) 빛을 받는 표면과 그렇지 않은 표면을 서로 다른 밝기로 표현할 수 있다.
   - 계산 결과는 깊이 테스트 등의 후속 처리를 거쳐 최종 화면에 반영된다.

- GPU는 이러한 정점 및 Fragment 연산을 대량으로 병렬 처리하여 렌더링 성능을 높인다.

### 장단점

- WebGL은 그래픽 렌더링을 세밀하게 제어할 수 있는 저수준 API이다.

#### 장점

- 렌더링 과정을 세밀하게 제어할 수 있다.
- 애플리케이션의 특성에 맞게 최적화할 수 있는 여지가 크다.
- 필요한 그래픽 효과나 렌더링 방식을 직접 구현할 수 있다.

#### 단점

- 단순한 삼각형 하나를 렌더링하는 데에도 많은 설정과 코드가 필요하다.
  - 정점 데이터 및 Buffer 생성
  - Shader 작성 및 컴파일
  - Shader에 필요한 데이터 전달
  - 렌더링 상태 설정 및 Draw Call 실행
- 카메라, 원근감, 조명, 애니메이션 등을 직접 구현하면 복잡도가 크게 증가한다.

따라서 실제 개발에서는 이러한 복잡한 처리를 추상화한 Three.js 같은 라이브러리를 활용하기도 한다.

## [Three.js](https://threejs.org/manual/pages/fundamentals.html)

- 웹 브라우저에서 3D 그래픽을 쉽게 구현할 수 있도록 도와주는 JavaScript 라이브러리
- 주로 WebGL을 활용하여 3D 그래픽을 렌더링하며, [WebGPU](https://threejs.org/manual/pages/webgpurenderer)도 지원한다.
- WebGL의 복잡한 저수준 처리를 추상화하여 개발자가 3D Scene을 직관적으로 구성하고 관리할 수 있도록 한다.

### WebGL과의 관계

- **WebGL**은 GPU를 활용하여 점, 선, 삼각형과 같은 기본 도형을 렌더링하는 저수준 API이다.
  - 3D 객체를 렌더링하려면 정점 데이터, Buffer, Shader, Matrix 등의 요소를 직접 설정하고 관리해야 한다.
- **Three.js**는 이러한 저수준 처리를 추상화하여 객체 중심의 API로 3D Scene을 구성할 수 있도록 한다.
  - EX) 정육면체를 렌더링하는 경우
    - **WebGL**: 정점 데이터와 Buffer를 구성하고, Shader와 좌표 변환 등을 직접 설정해야 한다.
    - **Three.js**: [`BoxGeometry`](https://threejs.org/docs/pages/BoxGeometry.html)로 형태를 정의하고, `Material`과 결합하여 `Mesh`를 생성한 뒤 `Scene`에 추가할 수 있다.

### 핵심 구성 요소

- **[`Scene`](https://threejs.org/docs/pages/Scene.html)**: 3D 객체, 조명 등을 배치하고 관리하는 공간
- **[`Camera`](https://threejs.org/docs/pages/Camera.html)**: 3D 공간을 바라보는 시점과 화면에 보이는 영역을 정의
- **[`Geometry`](https://threejs.org/manual/pages/fundamentals.html)**: 객체의 형태를 정의하는 정점 데이터
- **[`Material`](https://threejs.org/docs/pages/Material.html)**: 객체 표면의 색상, 질감, 빛에 대한 반응 등을 정의
- **[`Mesh`](https://threejs.org/docs/pages/Mesh.html)**: `Geometry`와 `Material`을 결합한 3D 객체
- **[`Renderer`](https://threejs.org/manual/pages/fundamentals.html)**: `Scene`과 `Camera`를 기반으로 최종 화면을 렌더링

### 특징

#### 다양한 3D 그래픽 기능 제공

- 조명, 그림자, Texture, Camera 등 다양한 기능을 제공한다.
- [Scene Graph](https://threejs.org/manual/pages/scenegraph.html)를 통해 객체 간의 계층 구조를 관리할 수 있다.
  - EX) 부모 객체를 이동하거나 회전시키면 자식 객체에도 변환이 적용된다.

#### 높은 수준의 추상화와 확장성

- 복잡한 렌더링 처리를 추상화하여 개발 생산성을 높인다.
- 기본 제공 기능만으로도 다양한 3D 콘텐츠를 구현할 수 있다.
- 필요한 경우 Custom Shader 등을 작성하여 렌더링 효과를 확장할 수 있다.

#### 문서와 커뮤니티

- [공식 문서](https://threejs.org/docs/)와 다양한 예제 및 [학습 자료](https://threejs.org/manual/)를 제공한다.
- 활발한 오픈소스 커뮤니티를 통해 기능 개선과 유지보수가 이루어지고 있다.

#### 한계

- 추상화 계층이 존재하기 때문에 Native WebGL만큼 모든 렌더링 과정을 자유롭게 제어하기는 어렵다.
- 라이브러리가 제공하는 구조와 기능을 이해해야 하며, 복잡한 3D 콘텐츠에서는 별도의 성능 최적화가 필요할 수 있다.