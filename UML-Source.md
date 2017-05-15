# Class Diagram

## ver3
@startuml
together {
  class Feed
  class Detect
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
  +int addSurface(Surface)
  +int removeSurface(Surface)
}

class GraphicManagerImpl {
  +void draw()
}

class Feed {
  Bitmap *m_surface
  getBitmap()
}

class Detect {
  array[][] getCoordinate(flags)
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

together {
  class Surface
  class Compositor
}

class Compositor {
  +void display(true)
}

class CompositorImpl {
  -Surface m_screen
  -Surface m_offScreen
  +int addRoot(Surfae)
  +int addRoot(Surfae, priority)
  +int removeRoot(index)
  +int removeRoot(Surface)
}

class Surface {
  -Bitmap m_bitmap
  -Data m_data
  {static} +Surface createSurface(url)
  {static} +Surface createSurface(file)
  {static} +Surface createSurface(type for test)
  +int dirty(true)
}

class SurfaceImpl {

}

class Draw {
}

GraphicManagerImpl -up--|> GraphicManager

GraphicManager --> FaceConfig

FaceConfig -- Detect

GraphicManagerImpl *-- Feed
Feed o-- GraphicManagerImpl
GraphicManagerImpl o-- Detect
GraphicManagerImpl *-- CompositorImpl
GraphicManagerImpl o-- SurfaceImpl

Feed <|-- FeedWebcam
Feed <|-- FeedAndroidCamera
Feed <|-- FeedIosCamera
Detect <|-- DetectOpenCV

FeedWebcam o-- OpenCV
DetectOpenCV o-- OpenCV


Compositor <|-- CompositorImpl
Surface <|-- SurfaceImpl
CompositorImpl *--SurfaceImpl

CompositorImpl *-- Draw
Draw <|-- OpenGL
@enduml

## ver2
@startuml
together {
  class Feed
  class Detect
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
  +int addSurface(url)
  +int addSurface(file)
}

class GraphicManagerImpl {
  +void draw()
}

class Feed {
  Bitmap *m_surface
  getBitmap()
}

class Detect {
  array[][] getCoordinate(flags)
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

together {
  class Surface
  class Compositor
}

class Compositor {
  +void display(true)
  +Surface getScreen()
}

class CompositorImpl {
  -Surface m_screen
  -Surface m_offScreen
  +int addRoot(Surfae)
  +int addRoot(Surfae, priority)
  +int removeRoot(index)
  +int removeRoot(Surface)
}

class Surface {
  -Bitmap m_bitmap
  +int onLoad(file)
  +int onLoad(url)
  +int dirty(true)
}

class SurfaceImpl {

}

class Draw {
}

GraphicManagerImpl -up--|> GraphicManager

GraphicManager --> FaceConfig

FaceConfig -- Detect

GraphicManagerImpl *-- Feed
Feed o-- GraphicManagerImpl
GraphicManagerImpl o-- Detect
GraphicManagerImpl *-- CompositorImpl
GraphicManagerImpl o-- SurfaceImpl

Feed <|-- FeedWebcam
Feed <|-- FeedAndroidCamera
Feed <|-- FeedIosCamera
Detect <|-- DetectOpenCV

FeedWebcam o-- OpenCV
DetectOpenCV o-- OpenCV


Compositor <|-- CompositorImpl
Surface <|-- SurfaceImpl
CompositorImpl *--SurfaceImpl

CompositorImpl *-- Draw
Draw <|-- OpenGL
@enduml

## ver1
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