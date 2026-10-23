# Animations

- Three.js에서 애니메이션은 Stop Motion(스톱모션)과 비슷한 방식으로 작동한다.
  - 객체의 상태를 조금 변경하고 렌더링하는 과정을 반복한다.
    - 객체의 상태 변경 → 렌더링 → 상태 변경 → 렌더링 ...
  - 렌더링 사이에 객체를 더 많이 움직일수록, 더 빠르게 움직이는 것처럼 보인다.
- 화면은 특정 주기로 갱신되며, 애니메이션은 Frame Rate(프레임률)의 영향을 받는다.
  - **Frame Rate**: 컴퓨터가 1초 동안 렌더링하는 Frame의 수(fps)
    - Frame Rate는 컴퓨터의 렌더링 성능과 브라우저의 실행 환경 등에 따라 달라진다.
  - **Refresh Rate(주사율)**: 모니터가 1초 동안 화면을 갱신하는 횟수(Hz)
    - Refresh Rate는 모니터가 물리적으로 화면을 갱신하는 횟수이다.
  - 일반적으로 60Hz 모니터는 초당 60번 화면을 갱신한다.
    - 약 16.7ms마다 화면을 한 번 갱신하는 셈이다.
    - 더 높은 Refresh Rate를 지원하는 모니터도 있으며, 컴퓨터의 렌더링 성능이 부족하면 실제 Frame Rate가 낮아질 수 있다.
- Three.js에서 애니메이션을 구현하려면 매 Frame마다 객체의 상태를 변경하고 렌더링하는 함수를 실행해야 한다.
  - 이를 위해 JavaScript에서 제공하는 `window.requestAnimationFrame()` 메서드를 사용할 수 있다.

## requestAnimationFrame

- JavaScript에서 웹 애니메이션을 부드럽고 효율적으로 구현하기 위해 사용하는 브라우저 내장 메서드
- `window.requestAnimationFrame()`은 브라우저의 다음 화면 갱신 전에 실행할 Callback 함수를 예약한다.
  - 브라우저의 화면 갱신 주기에 맞춰 Callback 함수를 실행한다.
  - 일반적으로 모니터의 Refresh Rate에 맞춰 실행되지만, 렌더링 성능이나 브라우저 상태 등에 따라 실행 빈도가 달라질 수 있다.
  - 브라우저 탭이 백그라운드로 전환되면 성능과 배터리 절약을 위해 Callback 실행이 일시 중단될 수 있다.
- Callback 함수는 한 번만 실행되므로, 애니메이션을 지속하려면 Callback 내부에서 `requestAnimationFrame()`을 다시 호출해야 한다.

```typescript
/**
 * Animate
 */
const tick = () =>
{
    // Update objects
    mesh.rotation.y += 0.01

    // Render
    renderer.render(scene, camera)

    // Call tick again on the next frame
    window.requestAnimationFrame(tick)
}

tick()
```

- 문제는 매 Frame마다 객체의 상태를 고정된 값으로 변경하면 Frame Rate에 따라 애니메이션 속도가 달라진다는 것이다.
  - Frame Rate가 높은 컴퓨터에서는 큐브가 더 빠르게 회전한다.
  - Frame Rate가 낮은 컴퓨터에서는 큐브가 더 느리게 회전한다.
  - EX) 매 Frame마다 0.01rad씩 회전한다면 다음과 같은 차이가 발생한다.
    - 30fps: 1초 동안 약 0.3rad 회전
    - 60fps: 1초 동안 약 0.6rad 회전
    - 120fps: 1초 동안 약 1.2rad 회전
- 따라서 Frame Rate와 관계없이 일정한 속도로 애니메이션을 구현하려면 Frame 사이에 경과한 시간을 반영해야 한다.

### Delta Time

- Frame Rate에 관계없이 애니메이션이 일관된 속도로 동작하도록 하려면, 시간을 기준으로 애니메이션을 제어해야 한다.
  - 이를 위해 **Delta Time(델타 타임)**을 사용한다.
    - **Delta Time**: 이전 Frame과 현재 Frame 사이에 경과한 시간

```typescript
let time = Date.now();

function tick() {
  // Time
  const currentTime = Date.now();
  const deltaTime = (currentTime - time) / 1000;

  time = currentTime;

  // Update objects
  mesh.rotation.y += 0.6 * deltaTime;

  // Render
  renderer.render(scene, camera);

  window.requestAnimationFrame(tick);
}

tick();
```
