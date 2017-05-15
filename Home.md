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

ver3.
![class diagram ver3](http://www.plantuml.com/plantuml/png/ZLJRRgCm47tdA_n8ql87LIKA949AaofKZLPL5Ramf9O08-DqDshxxplOXZX0f3xPS-O-Ssp93o0_G90lXv2qe4r35W1PBuGW8PNEZ-DeUIbe_S7IHrhHW_6wOPKaYoWAe-tUNuVRJHmEq7YJ391Tz13uZnqOHizHy8pmvYbQ1oyzlFLt1bokMl2JiuomYaatnnf1t99CbQTkWlu5CUlD6ac5T6sPrxO8KhUsAEYXSTjqUNkRTSbfbYL7aTCKN7FsAW4b_uIHzigCuh8kz9nKuhPErp9kfwtK3qoMj2RpSj_eY8ZXRZHiU-YwbGyLWfvUtrxVMik0Sv6nYafmJIkzowQ6AdXHBjvvYAeXhPgt0U8AXrPXIpF7gWyh2NYLiuErx9M_t2_y8DgludKqHgC_KJ9b-pG6rvj41S1zJ6tYqC6g6JacQzBFIii1BslUCCd5kOKpPk-1DNL1JwuKHtjtPzj-Rvx9GN0pgG2eBZ6Uvqa7TypPSYurCM0s3T-IMZ0kc3mDQALiM9N1lod5c6nT8QfImw5o_wukBHHIIH78y43n2pSiMVf3RZe_B1qPqv7vA8hPBynoLi1lxEIf1fBZt2KqikydOqAE1czSpDGjjkDxGG3bYMVb7MlF-xuVlBYXAV6yUul7ZcDnslEwBsug_XpLwZjKhvIZD3QQykFdi5UYNlBiMWnhA8wkuUxRbBI3zvIM0z2lCe7a3cW9WWvqCMyCRZuGfT5t_Gde53gmIczWsyR67STwMIhQeAkE54fdzp9uPJYGYqx7QaK3Ht511MihMAx-0m00)

ver2.
![class diagram ver2](http://www.plantuml.com/plantuml/png/TLJRRgCm47ttL_18ikKFLfKeSIAaDAb2rMfLLP4BGse9R6ISxaRR_VSrOqCSGjuyPsQEvt9iBG-WFq45VqaGv1Lhss09K0p60ZJaclmZnDehnPfFdZyomGukwmSNEbXIkg2xVRnPxBRfOeIcsso4lDA797ximGLzficpWRTFT9Ey3F0kVdNWQjs1Nv8N0HTSXwMf4THTK61vU5BiDwZP4DPgfdJesxBnJT2sjMN53ctONLTsfyi8mpdbxonM5DbHbIo7yAYgARZa5SnkJIwjcyfE3o_hgW-zu6u7w7xWkcPDCA_thQKrcDcOXVqCsmtcCANOwUtzxRsBJAHK1HTCcu9i0qFAjW6Hl61AT1ujjc9TyuuW5MQKmlGp8rvzff94Yf8VF0ciuzL-6ITqlqutz1gblsWs5Vjq3Mws6HAO7KpD_z33s8o-bd0spChQYQmRsN8jrRc5C-RlWRTDnKwXLaV0gnnJDuWiLm32d_cPObXdr2UOXM7y9IRBCklXNYyxANM88J2RXk-2Hd6fk3uD0Gfg-GKOmqK1VwOSxbgluBuGhDH9gzv_uA4da68jMU7KUudvGY-uqlsSnlnk6fuuZRmDOEo9Ln0TcoZwlXyza75e44Ntdkm8yIGOHVq_DSK_Dsxyq_1HIMDT1qtboJFj3TRB_T_Yy8P2R0q_lrr9h_2Hite4ng9GHei9gq6naI-LhSFTUqUFFTitQw-mn7YzW_qO7oV4UmZ8Dkggrmpw_5v6wZS3kUZqseqo8AW59EigMAt_0m00)

ver1.
![Class Diagram](http://www.plantuml.com/plantuml/png/ZLHTRvim57tdL_YHPUKVJ9K868gKGaIoHbDL8GyCHGfW6NTJjVQ_xzecu3XCsfllkL_d7bzR30qLhvIZFmv2vPcC8ueehMOZf8AMOZ4v-UryEjg8EM6lRVb8Uj9C5RwslK0HnY7E2pyDyom9BJJ93XPomjl0Vxo08JxYu0XmjiTfy3J3kN-Qm7WdmLz3Mw6sRuLR0r_Axr2bgAeJiAJyonms2iA5Qze3Cqqgz9ZHcJIZAzlLydGT0JLl_9_EgXH9nyvA3c_RYeumr1NZ6wz9IPSCgRAAcK8sImn2S2SQTeqUcgFA8PoJz-UNvnSP6Gm3hzgU2EhQj2HfVI_Be6F9MmOokUATqJl4G9giZg2lrYqO-f8oeMQNjgk9R8og6QDzyAG7NAv1PMZNHj9AUf0TQe73c1hwG8UwROnrsVbn4Va1BdP9YczH_0CVrcBtjs2Q7LG167JjBfiBR4baCvBBLcpp97uuNa671p_VNo5vzZqDhv0uzqF_c6JfV_DOsHtlZNdUnxsrLdOeyhnxGz4rxpATunZQUzxbOLkWVDwE8ScChP3SW5Fz5MgL1x1kWzRoXgNxFwhgbhhkju-fpOd-B4bdWNvVSTZ0W7IK4ykN3EE4Joz7UVHPxwcQT8BX947uN9obc-9wYJKIJTnPKcSutlq5)
### Sequence Diagram
![Sequnce Diagram](http://www.plantuml.com/plantuml/png/TP1DZi8m38NtdE9TW3b05wmGNR614vZKQItH93YkAcvFcfbA33-ho7cV_PxTAgL1t942zQpOxd1WxXhqRCYJUdAyGVt3jeZjFxo1NuILAs3xDcxFniuQdFWsSJPqjGQJ6v18BIDw_DdyiX-DJcoJXWfck1Yraq36a80kJfShWrJflcJOAytLkRmDpdnTPYQIO1Bwuf-TIZA9uKlWshR6hNsGiQWPizYmNCOuF6Vm6iTrBnyLHM3zUKhoPPawkzpl8ZPIWiKNy040)

# Reference
1. android image format - [link](https://developer.android.com/reference/android/graphics/ImageFormat.html)
2. ios image format - [link](https://developer.apple.com/library/content/documentation/2DDrawing/Conceptual/DrawingPrintingiOS/LoadingImages/LoadingImages.html#//apple_ref/doc/uid/TP40010156-CH17-SW7)
3. OpenGL sample for glwf - [Link](http://blog.hwrd.me/2014/05/07/beginning-opengl-development-on-os-x/)