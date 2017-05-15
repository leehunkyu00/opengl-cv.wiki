Welcome to the opengl-cv wiki!
# 개발환경
maxOS 10.12.4
opengl util library - glfw (license : [zlib/libpng license](http://www.glfw.org/license.html))

# 목적
feed image(webcam, android camera 등)에 스티커를 붙이거나 얼굴은 분석하여 이미지를 덧씌우는 그래픽 엔진을 구성한다.

# 구성
Class는 크게 3가지로 구분을 한다.
Image feeder, Detecter, Drawer

feeder는 android camera, ios camefa, webcam등이고
Detecter는 OpenCV 등이고
Drawer는 OpenGL 등 이다.

## Window system compositor

**안드로이드 카메라 위에 다양한 스티커가 붙여질때, 스티커의 객체 관리를 위한 Window 관리**
[Compositing_window_manager](https://en.wikipedia.org/wiki/Compositing_window_manager)
1. 각각의 window에서 off-screen buffer를 제공한다. 그리고 display memory에 이미지를 출력하는 과정도 필요하다
2. window system compositor는 추가적인 동작을 수행한다. 예를 들면  blending, fading, scaling, rotation, duplication, bending and contortion, shuffling, blurring, redirecting applications, and translating windows이다.

=> 1. Surface를 만들고 우선순위를 두어 main surface 중 off-buffer에 그리게 한다.
   2. root.add(surface) / root.add(surface, priority)를 하여 추가된 surface중 durty flag가 켜진 것이 있으면 전체를 다시 off-buffer에 그리고 전부 다 그리면 switch한다.

## Detect와 Draw는 부위를 그룹화시킨 데이터를 갖고 있어야한다.
Config.setDesc(int flags)
Config.getdesc()
이 functions을 통해서 선택 부위를 편하게 공유한다.

## drawer는 각 부위별 명세를 그룹화 할 수 있어야한다.
Example)
makeup type1.
line - sharp
eyes - gradation colors(fade out)
lip - bright
nose - highlight

makeup type2.
line - round
eyes - one colors
lip - auto scale
nose - highlight

# Class Concept
## Surface class
description data를 갖고 있으면서 그 정보를 이용하여 texture(메모리에 올라간 이미지)를 갖고 있는 클래스
그래서 compositor에서 surface가 등록되면 하나의 main surface에 여러 surface가 겹쳐지게 된다.

# UML

## UML source
### TODO List

1. Image가 들어오고 나가는 과정을 자세히 생각해보기.
(android를 예를 들면 카메라에서 이미지를 갖고 온 다음에, 카메라로 가공된 이미지를 출력하는 과정)
2. Draw class에서 어떻게 description을 정리해야하는지 좀 자세히 생각해보기
3. m_surface를 가공하는 과정에 대해서 생각해보기
4. Engine의 기본 image type은 bitmap으로 하는게 맞는지 조사해보기
5. life cycle에 대해서 정의하기
6. Feeder에 맞는 lock system 고민해보기. 현재 하나의 surface로 feed, (detect), draw가 이루어 진다. 이에 따른 lock을 어떻게 구성해야하는지 생각해보기
7. OpenGL을 공부해서 init 등 함수를 어떻게 구성해야하는지 고민해보기
8. OpenGL로 특정 영역(coordination)에서 어떻게 색을 입혀나가는지 sample찾아보기(우선 android향)
9. window system을 관리하는 compositor를 구현해야한다. With 여러개의 surface를 관리하면서 durty에 따라 화면에 출력하는 것을 관리하는 class가 필요하다.(Window system이라고 이름 붙이고 surface에 변화가 생기면 compositor에 durty check를 하고 화면을 갱신해야한다.)

### Class Diagram
![ClassDiagram ver3](http://www.plantuml.com/plantuml/png/bLJRRgCm47tdA_m8QP7s0tOhKI0HKff4ITLeLLN81KCi0KPcajsexR-liGrnW4ZT9_2PY-VCd36mdC21SFHX8PGKk6dGd92qFmG4I0BMbsMfyuBZ-a2J9rpXN4VTqGhGF0o3S1jxgs2xZe816grt0sGVFlhUKmS6uNFeFmjulGbN_aiFRxsz1XTB0NuqW84cNyWTL576j1AsAY6crzsrrmm9ff7sivtsaXFbSCG5EZ6Q8bfHi3F1dV1xb4hQye_ZFuGxltwO0Mrr8X47UzB0wXvlCpS4L1ld1SuRk_N9sZ-d8uhJT7Va6HPrwU-ijt5IiXFvfhb5Q9MIlywjYKLbNQYfoT9QThRXtCvUcXyfbBX6ip9kL6w1YVufs8nGp6GCvXoVNzzUtrfFdp6UqWe3iJNPFcHTayf_aI7kfVMIaZ8DHsNK9ohnMPNHt93Uqbl4SyyFusMq2iTe-3lSJVbknk1glPC9nCIcPfLti2G3uzNPzRrIPv-LDMieC7wXSC7CET2cBl3P1duapfHlFpTNto54toISaEeQOrcsw-1EMrl6G2c7EDFmFQevPPp2UI0iwQCLDJReQus2kq9afLf3PVmkVreem805a8hFrQfskaQYTY6PNkx0QPMZ8o-S_t3FQ44s60xVYcafmRacA1C30TA0Omo5mzaUizEpC7P0R940n7bYsTnZxRgV3uCz7BeYrtqmr6rPXj9Tjtk6f_BFX5a-sN9tcJYDdQRYs2NjZQpNwhkLmsYAfMhu-QbBsfFt19S3qAjIBhhhuv9mFB15hD6uVbQaHVshfq5TeHBBwpLi-fYuPHdx9hCDM7MAbJQJos3tH4Ekc8xDKWQMr89CrbQmMFu3)

### Sequence Diagram
![Sequnce Diagram](http://www.plantuml.com/plantuml/png/TP1DZi8m38NtdE9TW3b05wmGNR614vZKQItH93YkAcvFcfbA33-ho7cV_PxTAgL1t942zQpOxd1WxXhqRCYJUdAyGVt3jeZjFxo1NuILAs3xDcxFniuQdFWsSJPqjGQJ6v18BIDw_DdyiX-DJcoJXWfck1Yraq36a80kJfShWrJflcJOAytLkRmDpdnTPYQIO1Bwuf-TIZA9uKlWshR6hNsGiQWPizYmNCOuF6Vm6iTrBnyLHM3zUKhoPPawkzpl8ZPIWiKNy040)

# 개발 History
## 17. 05. 15
Surface는 texture를 저장하고 있는 클래스이지만 현재 OpenGL 2.x에서 texture를 별도로 저장하는 방법의 조사가 없기 때문에 Compositor와 Surface의 구현은 후위로 미룬다.

따라서, (1)openCV의 webcam으로 이미지를 받아온 후 (2)얼굴을 Detect한 얼굴 좌표 주변에 (3)주전자나 물체가 공전하는 코드를 구현한다.

# Reference
1. android image format - [link](https://developer.android.com/reference/android/graphics/ImageFormat.html)
2. ios image format - [link](https://developer.apple.com/library/content/documentation/2DDrawing/Conceptual/DrawingPrintingiOS/LoadingImages/LoadingImages.html#//apple_ref/doc/uid/TP40010156-CH17-SW7)
3. OpenGL sample for glwf - [Link](http://blog.hwrd.me/2014/05/07/beginning-opengl-development-on-os-x/)