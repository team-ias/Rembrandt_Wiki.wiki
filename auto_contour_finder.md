## [AutoContourFinder](https://github.com/nextlab-ai/image_preprocessing/wiki/AutoContourFinder)
* 내부 & 외부 윤곽선 검출 및 표시 class

## ContourMode
* 윤곽선 형태 지정 class
  * 내부, 외부 선택
    * INNER
    * OUTER
  
  * 형태
    * RECTANGLE(외접 직사각형, 기울어진 형태 가능)
    * BOUNDING(외접 직사각형, YOLO BOX와 같은 형태)
    * ELLIPSE(타원)
    * POLYGON(다각형, original 대비 적은 점의 수)
    * ORIGINAL(다각형, 탐지 원본)