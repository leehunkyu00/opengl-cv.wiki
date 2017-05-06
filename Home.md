Welcome to the opengl-cv wiki!
# 목적
Face를 분석해서 auto makeup을 하는 그래픽 엔진을 구성한다.

# 구성
Class는 크게 3가지로 구분을 한다.
Image feeder, Detecter, Drawer

feeder는 android camera, ios camefa, webcam등이고
Detecter는 OpenCV 등이고
Drawer는 OpenGL 등 이다.

특히 drawer는 각 부위별 명세를 그룹화 할 수 있어야한다.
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

