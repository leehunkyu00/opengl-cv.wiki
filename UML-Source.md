# Class Diagram
@startuml
together {
  class Feed
  class Detect
  class Draw
}
class GraphicManager {
  +int FEEDER_ANDROID
  +int FEEDER_IOS
  +int FEEDER_WEBCAM
  +int DETECTER_OPENCV
  +int DRAWER_OPENGL
  +void init(feeder, detecter, drawer)
  +void start()
  +void stop()
  +void setDetectFlags(int flags)
  +void setDrawFlags(int flags)
}

class GraphicManagerImpl {
  -Bitmap m_surface
}

class Feed {
  Bitmap *m_surface
  getBitmap()
}

class Detect {
  array[][] getCoordinate(flags)
}

class Draw {
  +void setDescripter(type, partOfFace, drawConcept)
  +draw(Bitmap*)
}

class OpenCV {
  -void init()
  +OpenCV* getInstance()

}

class FaceConfig {
  +int FLAG_FACE_LINE
  +int FLAG_FACE_EYES
  +int FLAG_FACE_LIP
  +int FLAG_FACE_NOSE
  +setFlags(int flags)
  +getFlags()
}

class DrawConfig {
  +int DRAW_BRIGHT
  +int DRAW_SHARP
  +int DRAW_ROUND
  +int DRAW_GRADATION
  +setFlags(int flags)
  +getFlags()
}

GraphicManagerImpl -up--|> GraphicManager

GraphicManager --> FaceConfig
GraphicManager --> DrawConfig

FaceConfig -- Detect
FaceConfig -- Draw

DrawConfig -- Draw

GraphicManagerImpl *-- Feed
Feed o-- GraphicManagerImpl
GraphicManagerImpl o-- Detect
GraphicManagerImpl *-- Draw


Feed <|-- FeedWebcam
Feed <|-- FeedAndroidCamera
Feed <|-- FeedIosCamera
Detect <|-- DetectOpenCV
Draw <|-- DrawOpenGL

FeedWebcam o-- OpenCV
DetectOpenCV o-- OpenCV

DrawOpenGL o-- OpenGL
@enduml

# Sequence Diagram
@startuml
GraphicManager -> Feed: get surface
  Feed --> GraphicManager: feed surface

  GraphicManager -> Detect: Request detect each parts of face
  Detect --> GraphicManager: Return faces coordinate in double array

  Draw -> Draw: Select painting description

  GraphicManager -> Draw: Request paint images with getten coordinate from detect for order.
  Draw -> GraphicManager: Return painted bitmap to GraphicManager
@enduml