## [ImageProcessor](https://github.com/nextlab-ai/image_preprocessing/wiki/ImageProcessor)
* 이미지 전처리 함수 모음 class

## AutomaticFoodFilter(config_file, section_name)
* JSON 파일을 이용해서 ImageProcessor 내의 함수를 순차적으로 적용한 결과를 얻을 수 있는 class
  * `config_file`: JSON file path
  * `section_name`: 원하는 음식물 이름
```python
# 돈육 전처리 class 제작
config_file = '../food_config.json'
section_name = 'automatic_pork'
pork = AutomaticFoodFilter(config_file, section_name)

result_image = pork.process_image(test_image)
```

## SharpeningFilter
* sharpening 필터를 선택해서 적용할 수 있는 class

## BGR
* ### 기본
    | **Color**      | **BGR**            |
    |:--------------:|:------------------:|
    | RED            | (0, 0, 255)        |
    | ORANGE         | (0, 165, 255)      |
    | YELLOW         | (255, 255, 0)      |
    | GREEN          | (0, 255, 0)        |
    | BLUE           | (255, 0, 0)        |
    | MIDNIGHT_BLUE  | (112, 25, 25)      |
    | PURPLE         | (150, 123, 220)    |
    | PINK           | (203, 192, 255)    |
    | BLACK          | (0, 0, 0)          |
    | WHITE          | (255, 255, 255)    |
* ### custom 색 추가 함수    
  **`BGR.add_color('GOLD', (255, 215, 0))`**

## 기타 함수
### split_image
* 이미지를 가로로 2번, 세로로 1번으로 나누는 함수    
* **`(image: np.np.ndarray) -> List[np.ndarray]`**
### concatenate_horizontally
* 이미지를 가로로 합치는 함수 (크기 일치 여부 확인 및 조정)
* **`(images: List[np.ndarray]) -> np.ndarray`**
### concatenate_vertically
* 이미지를 세로로 합치는 함수 (크기 일치 여부 확인 및 조정)
* **`(images: List[np.ndarray]) -> np.ndarray`**
### merge_images
* 6개의 이미지를 하나로 합치는 함수
* **`(images: List[np.ndarray]) -> np.ndarray`**