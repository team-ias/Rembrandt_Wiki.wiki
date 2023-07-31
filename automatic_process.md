## BGR_FILTER

## [ImageProcessor](https://github.com/nextlab-ai/image_preprocessing/wiki/ImageProcessor)
* 이미지 전처리 함수 모음 class

## BGR_FILTER(config_file, section_name)
* **`3체널`** 이미지를 자동으로 처리할 수 있는 CLASS
* JSON 파일을 이용해서 ImageProcessor 내의 함수를 순차적으로 적용한 결과를 얻을 수 있는 class
  * `config_file`: JSON file path
  * `section_name`: 원하는 음식물 이름
```python
# 돈육 전처리 class 제작
config_file = '../food_config.json'
section_name = 'automatic_pork'
pork = BGR_FILTER(config_file, section_name)

result_image = pork.process_image(test_image)
```

## GRAY_FILTER(config_file, section_name)
* **`1체널`** 이미지를 자동으로 처리할 수 있는 CLASS
* JSON 파일을 이용해서 ImageProcessor 내의 함수를 순차적으로 적용한 결과를 얻을 수 있는 class
  * `config_file`: JSON file path
  * `section_name`: 원하는 음식물 이름
```python
# 돈육 전처리 class 제작
config_file = '../food_config.json'
section_name = 'automatic_pork'
pork = GRAY_FILTER(config_file, section_name)

result_image = pork.process_image(test_image)
```

## AutomaticImageFilter(config_file, section_name)
* **`1•3체널`** 이미지를 자동으로 처리할 수 있는 CLASS
* JSON 파일을 이용해서 ImageProcessor 내의 함수를 순차적으로 적용한 결과를 얻을 수 있는 class
  * `config_file`: JSON file path
  * `section_name`: 원하는 음식물 이름
```python
# 돈육 전처리 class 제작
config_file = '../food_config.json'
section_name = 'automatic_pork'
pork = AutomaticImageFilter(config_file, section_name)

result_image = pork.process_image(test_image)
```