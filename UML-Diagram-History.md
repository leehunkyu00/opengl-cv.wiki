# Class Diagram

## ver3

![class diagram ver3](http://www.plantuml.com/plantuml/png/ZLJRRgCm47tdA_n8ql87LIKA949AaofKZLPL5Ramf9O08-DqDshxxplOXZX0f3xPS-O-Ssp93o0_G90lXv2qe4r35W1PBuGW8PNEZ-DeUIbe_S7IHrhHW_6wOPKaYoWAe-tUNuVRJHmEq7YJ391Tz13uZnqOHizHy8pmvYbQ1oyzlFLt1bokMl2JiuomYaatnnf1t99CbQTkWlu5CUlD6ac5T6sPrxO8KhUsAEYXSTjqUNkRTSbfbYL7aTCKN7FsAW4b_uIHzigCuh8kz9nKuhPErp9kfwtK3qoMj2RpSj_eY8ZXRZHiU-YwbGyLWfvUtrxVMik0Sv6nYafmJIkzowQ6AdXHBjvvYAeXhPgt0U8AXrPXIpF7gWyh2NYLiuErx9M_t2_y8DgludKqHgC_KJ9b-pG6rvj41S1zJ6tYqC6g6JacQzBFIii1BslUCCd5kOKpPk-1DNL1JwuKHtjtPzj-Rvx9GN0pgG2eBZ6Uvqa7TypPSYurCM0s3T-IMZ0kc3mDQALiM9N1lod5c6nT8QfImw5o_wukBHHIIH78y43n2pSiMVf3RZe_B1qPqv7vA8hPBynoLi1lxEIf1fBZt2KqikydOqAE1czSpDGjjkDxGG3bYMVb7MlF-xuVlBYXAV6yUul7ZcDnslEwBsug_XpLwZjKhvIZD3QQykFdi5UYNlBiMWnhA8wkuUxRbBI3zvIM0z2lCe7a3cW9WWvqCMyCRZuGfT5t_Gde53gmIczWsyR67STwMIhQeAkE54fdzp9uPJYGYqx7QaK3Ht511MihMAx-0m00)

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

![class diagram ver2](http://www.plantuml.com/plantuml/png/TLJRRgCm47ttL_18ikKFLfKeSIAaDAb2rMfLLP4BGse9R6ISxaRR_VSrOqCSGjuyPsQEvt9iBG-WFq45VqaGv1Lhss09K0p60ZJaclmZnDehnPfFdZyomGukwmSNEbXIkg2xVRnPxBRfOeIcsso4lDA797ximGLzficpWRTFT9Ey3F0kVdNWQjs1Nv8N0HTSXwMf4THTK61vU5BiDwZP4DPgfdJesxBnJT2sjMN53ctONLTsfyi8mpdbxonM5DbHbIo7yAYgARZa5SnkJIwjcyfE3o_hgW-zu6u7w7xWkcPDCA_thQKrcDcOXVqCsmtcCANOwUtzxRsBJAHK1HTCcu9i0qFAjW6Hl61AT1ujjc9TyuuW5MQKmlGp8rvzff94Yf8VF0ciuzL-6ITqlqutz1gblsWs5Vjq3Mws6HAO7KpD_z33s8o-bd0spChQYQmRsN8jrRc5C-RlWRTDnKwXLaV0gnnJDuWiLm32d_cPObXdr2UOXM7y9IRBCklXNYyxANM88J2RXk-2Hd6fk3uD0Gfg-GKOmqK1VwOSxbgluBuGhDH9gzv_uA4da68jMU7KUudvGY-uqlsSnlnk6fuuZRmDOEo9Ln0TcoZwlXyza75e44Ntdkm8yIGOHVq_DSK_Dsxyq_1HIMDT1qtboJFj3TRB_T_Yy8P2R0q_lrr9h_2Hite4ng9GHei9gq6naI-LhSFTUqUFFTitQw-mn7YzW_qO7oV4UmZ8Dkggrmpw_5v6wZS3kUZqseqo8AW59EigMAt_0m00)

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

![Class Diagram](http://www.plantuml.com/plantuml/png/ZLHTRvim57tdL_YHPUKVJ9K868gKGaIoHbDL8GyCHGfW6NTJjVQ_xzecu3XCsfllkL_d7bzR30qLhvIZFmv2vPcC8ueehMOZf8AMOZ4v-UryEjg8EM6lRVb8Uj9C5RwslK0HnY7E2pyDyom9BJJ93XPomjl0Vxo08JxYu0XmjiTfy3J3kN-Qm7WdmLz3Mw6sRuLR0r_Axr2bgAeJiAJyonms2iA5Qze3Cqqgz9ZHcJIZAzlLydGT0JLl_9_EgXH9nyvA3c_RYeumr1NZ6wz9IPSCgRAAcK8sImn2S2SQTeqUcgFA8PoJz-UNvnSP6Gm3hzgU2EhQj2HfVI_Be6F9MmOokUATqJl4G9giZg2lrYqO-f8oeMQNjgk9R8og6QDzyAG7NAv1PMZNHj9AUf0TQe73c1hwG8UwROnrsVbn4Va1BdP9YczH_0CVrcBtjs2Q7LG167JjBfiBR4baCvBBLcpp97uuNa671p_VNo5vzZqDhv0uzqF_c6JfV_DOsHtlZNdUnxsrLdOeyhnxGz4rxpATunZQUzxbOLkWVDwE8ScChP3SW5Fz5MgL1x1kWzRoXgNxFwhgbhhkju-fpOd-B4bdWNvVSTZ0W7IK4ykN3EE4Joz7UVHPxwcQT8BX947uN9obc-9wYJKIJTnPKcSutlq5)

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