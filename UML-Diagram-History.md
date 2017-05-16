# Class Diagram

## ver 4
![class diagram ver4](http://www.plantuml.com/plantuml/png/bLPRZvf057xdLyoZk2LfNxVMn29QqrtTgEccJsOM1fq4638St9gs_xrdBk28cDq-CNpdCkVs7G2nPt1Walps28apMbLanbZIlamPi1ZEhxmgCtho_dgU0UQIbWSUFzA2xgsNEru0cKNHD5hl9ilfUhMOTj35QjD1dgEluUIn0QVHDWgt2A-UecNueuNNasSBpXyG_5q11Hx_9K4dYdp72vGLCNErxYwrXWGpNrYzWQykEN89DSt8KV24y8B38CLQCFc19BeC-YJfAvF-bu-kWOeE7KaOz0f4sUBASyN0b7MMqNqrK3gfElbDeZH9DhLCASPbdyDM9bakZkoTOeNm8c6__5iTM-HbfhiMgBPZvKp62Z0n3X5hicypK4KOE3wrhV9YBzQbpT6_gsJyQRKZ7eGShV4nmXZ7PAmiGY5amWiA5sQhaXNX3srsRcKii76a6I0xFkGB-NX3oqpKRhbQHczhpIQXqlhKfgj7GPVO1DCtEYQZRz_RdCPsQ6Qg4V7n_lwHuYsgADgWGSwL-kpK4sr2KQHyxp3gOJBNeUqU5ile6er-Hfi-tQThSBdQQ0SuY7qZk6zWtGMutX2so-rxAF9IL1mBS4xXZ9aKpDoOzJ40MJE_J_SyZiqavRigbemLbvX8qqq3DvHP2m664CplXp-GKd8XEPmwVD4wbYZN0dkj4t0JY8vq_b0hWtm7x1VKaYqIpHuAL5C7m-SbS54C2W4d1ZWMAIzqYC6B49bIgYMSBcQouJN1994FBTr1yc9FQfdv_w6UyemzKJYyoqQb0gUIaHGx1wm2t-aUXZcuBeDjciDqN0-6v-v2RPhlAmOwmsw_AMGqUkLPHbuOLgZ2k5ao7hjUvraDRoef-g4IHev1OLfag-IOmPPaB0LpmeLi3gyyWOCv7XZV7q0vwbcGGLq6mPznPtTsLKaGZ1tgUfv3uo1eFgLz_WMAzMVtXioQzaY7ABsapoqVJhCmChMmHt_ijS_i9QPv1vmKYSIsXJHdadPa2r5Pt2vrBJ5dioBD5SQnljx2hewBUvwpCBItJbODvRJCpQMpFB0W5vbUY_LuUdf6jJCL0VvFtAfkyylJZgcoKRFu3m00)

@startuml
together {
  class Feed
  class Detect
  class Display
}

class GraphicManager {
  +int FEEDER_ANDROID
  +int FEEDER_IOS
  +int FEEDER_WEBCAM
  +int DETECTER_OPENCV
  +int DRAWER_OPENGL
  {static} -GraphicManager m_instance
  {static} +GraphicManager* getInstance()
  +virtual void init(feeder, detecter, drawer)=0
  +virtual int start()=0
  +virtual int stop()=0
  +void setDetectFlags(int flags)
  +int addSurface(Surface*)
  +int removeSurface(Surface*)
  +int removeSurface(int index)
}

class GraphicManagerImpl {
  -Feed* m_feeder
  -Detect* m_detecter
  +void draw()
}

class Feed {
  Surface getImage()
}

class Detect {
  vector<Rect<int> > getCoordinate()
}

class OpenCV {
  {static} +const int FEED_WEBCAM = 0
  {static} +const int DETECT_NONE = 0
  {static} +const int DETECT_FACE = 1
  +void init()
  +OpenCV* getInstance()
  +vector<HKRect<int>> detectFace(cv::Mat image)
  +cv::Mat getImage();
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
  -GLuint m_textureId
  -Data m_description(notyet define)
  -bool m_durty
  {static} +Surface* createSurface(String url)
  {static} +Surface* createSurface(String filePath)
  {static} +Surface* createSurface(int type for test)
  +void dirty()
}

class SurfaceImpl {

}

class Draw {
  virtual void display() = 0;
}

class Display <<will be desinged>>{

}

class Glut <<will be desinged>>{

}

class Rect << template T>>{
  +T left
  +T top
  +T width
  +T height
}

GraphicManagerImpl -up--|> GraphicManager

GraphicManager --> FaceConfig

FaceConfig -- Detect

GraphicManagerImpl o-- Feed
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

GraphicManagerImpl *-- Display
Display <|-- Glut
@enduml

## ver3


![class diagram ver3](http://www.plantuml.com/plantuml/png/bLJRRgCm47tdA_m8QP7s0tOhKI0HKff4ITLeLLN81KCi0KPcajsexR-liGrnW4ZT9_2PY-VCd36mdC21SFHX8PGKk6dGd92qFmG4I0BMbsMfyuBZ-a2J9rpXN4VTqGhGF0o3S1jxgs2xZe816grt0sGVFlhUKmS6uNFeFmjulGbN_aiFRxsz1XTB0NuqW84cNyWTL576j1AsAY6crzsrrmm9ff7sivtsaXFbSCG5EZ6Q8bfHi3F1dV1xb4hQye_ZFuGxltwO0Mrr8X47UzB0wXvlCpS4L1ld1SuRk_N9sZ-d8uhJT7Va6HPrwU-ijt5IiXFvfhb5Q9MIlywjYKLbNQYfoT9QThRXtCvUcXyfbBX6ip9kL6w1YVufs8nGp6GCvXoVNzzUtrfFdp6UqWe3iJNPFcHTayf_aI7kfVMIaZ8DHsNK9ohnMPNHt93Uqbl4SyyFusMq2iTe-3lSJVbknk1glPC9nCIcPfLti2G3uzNPzRrIPv-LDMieC7wXSC7CET2cBl3P1duapfHlFpTNto54toISaEeQOrcsw-1EMrl6G2c7EDFmFQevPPp2UI0iwQCLDJReQus2kq9afLf3PVmkVreem805a8hFrQfskaQYTY6PNkx0QPMZ8o-S_t3FQ44s60xVYcafmRacA1C30TA0Omo5mzaUizEpC7P0R940n7bYsTnZxRgV3uCz7BeYrtqmr6rPXj9Tjtk6f_BFX5a-sN9tcJYDdQRYs2NjZQpNwhkLmsYAfMhu-QbBsfFt19S3qAjIBhhhuv9mFB15hD6uVbQaHVshfq5TeHBBwpLi-fYuPHdx9hCDM7MAbJQJos3tH4Ekc8xDKWQMr89CrbQmMFu3) 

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
  {static} -GraphicManager m_instance
  {static} +GraphicManager* getInstance()
  +virtual void init(feeder, detecter, drawer)=0
  +virtual int start()=0
  +virtual int stop()=0
  +void setDetectFlags(int flags)
  +int addSurface(Surface*)
  +int removeSurface(Surface*)
  +int removeSurface(int index)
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
  {static} +Surface* createSurface(String url)
  {static} +Surface* createSurface(String filePath)
  {static} +Surface* createSurface(int type for test)
  +void dirty()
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