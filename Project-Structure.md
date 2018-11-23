# Overview

![Project structure](http://www.plantuml.com/plantuml/svg/RP9HYjim48RVTOffdbgeVG1Jmj9j5bB8Ui4BM-ZcGPL6YR2iCTAaRYczH2_GW_HIFSBQYGpQ94-oP_xv_q-3RYBBm8VE2UNee67njFvIDyq2VWc0hxKnLbdfO4yTGYztk1M_XUYbQiTlM3m4x6MmVfVqW_r1CHO6MUstXQR15ykvg8ZQRGMFGVfeA7J014-hZrDQeT5OZngckkGfubeqbC7kzbmkpu8gk9jEeB5jFIWPD6Z9yja3mDk7SVGzsEvu13d0vwQ-VoU4L4m1DYZ4Aq98s5F74oCuD5p1_xz__i4jQJpPhun1nV5Djei6mtSCZTKuBmE_9TjmMji6ynlatSncNQVnIAf5BYrjfxyxsIAiwwFFwrduK1JBN5v1xPtr-Enx9tzQlxiOA2U0v3Z9ZJdf6IEF-epcrbdqVErInyOS_WbLkzAMAHm1CvWaE1khu1vveD2A6IDHNGe7wpKDPK-HDnZZI9NXFHAvU4R6GVgqfhm2Lp3IQtIIKToWruVElG00)

<details>
  <summary>Image source</summary>

  Powered by [plantuml](https://plantuml.com/)

  ```plantuml
  @startuml
  cloud "WIXOSS" {
    [Official home page]
  }

  package "Preparing" {
    [wixoss-fetch]-down->[wixoss-cook]: Transform to WEBXOSS-defined format
  }

  [Official home page] .right.> [wixoss-fetch]: Fetch origin card data\n   (Page, image, raw JSON)

  actor Me

  [wixoss-cook] -down-> Me
  note left: 💻 Code card Effects!

  package "ServerSide" {
    [webxoss-core]
  }

  Me .right.> [webxoss-core]

  package "IO" {
    [socket.io]
    [Fake IO]
  }

  [webxoss-core] <--> [socket.io]: Online\nplaying
  [webxoss-core] <..> [Fake IO]: Offline\ntesting

  package "ClientSide" {
    [webxoss-client] <--> [DeckEditor]
  }

  [socket.io] <--> [webxoss-client]: Network
  [Fake IO] <..> [webxoss-client]: window.postMessage

  package "Tools" {
    [webxoss-tran]
  }

  [webxoss-tran] -> [webxoss-client]: Translate
  @enduml
  ```
</details>