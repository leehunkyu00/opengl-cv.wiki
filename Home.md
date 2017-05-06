Welcome to the opengl-cv wiki!
# 목적
Face를 분석해서 auto makeup을 하는 그래픽 엔진을 구성한다.

# 구성
Class는 크게 3가지로 구분을 한다.
Image feeder, Detecter, Drawer

feeder는 android camera, ios camefa, webcam등이고
Detecter는 OpenCV 등이고
Drawer는 OpenGL 등 이다.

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

# UML

## UML source

### Class Diagram
@startuml
class GraphicManager {
  -Bitmap m_surface
  -int m_detect_flags
  +void setDetectFlags()
  +void getDetectFlags()

}

class Feed {
  Bitmap *m_surface
  getBitmap()
}

class Detect {
  array[][] getCoordinate(String, flags)
}

class Draw {
  +int 
  +void setDescripter(type, partOfFace, drawConcept)
  +draw(Bitmap*)
}

class OpenCV {
  -void init()
  +OpenCV* getInstance()

}

class Config {
  int FLAG_FACE_LINE
  int FLAG_FACE_EYES
  int FLAG_FACE_LIP
  int FLAG_FACE_NOSE
}

Config -- Detect
Config -- Draw

GraphicManager *-- Feed
Feed o-- GraphicManager
GraphicManager o-- Detect
GraphicManager *-- Draw


Feed <|-- FeedWebcam
Feed <|-- FeedAndroidCamera
Feed <|-- FeedIosCamera
Detect <|-- DetectOpenCV
Draw <|-- DrawOpenGL

FeedWebcam o-- OpenCV
DetectOpenCV o-- OpenCV

DrawOpenGL o-- OpenGL
@enduml

### Sequence Diagram
@startuml
GraphicManager -> Feed: get surface
  Feed --> GraphicManager: feed surface

  GraphicManager -> Detect: Request detect each parts of face
  Detect --> GraphicManager: Return faces coordinate in double array

  Draw -> Draw: Select painting description

  GraphicManager -> Draw: Request paint images with getten coordinate from detect for order.
  Draw -> GraphicManager: Return painted bitmap to GraphicManager
@enduml
