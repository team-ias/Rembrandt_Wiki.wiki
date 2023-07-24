# process_image
* 주어진 이미지에 여러 이미지 처리 함수를 순차적으로 적용합니다.
* json         

        {
          "음식물 이름": {
            "functions": [
              {
                "filter_name": "함수 이름",
                "params": {
                  "파라미터 이름": float
                }
              }
            ]
          }
        }

# 이미지 전처리 함수 (functions)
## apply_clahe
* 이미지에 CLAHE (Contrast Limited Adaptive Histogram Equalization)를 적용합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * clip_limit (float): CLAHE의 클리핑 한계값. 기본값은 1입니다.
  * tile_grid_size (tuple): CLAHE의 타일 그리드 크기. 기본값은 (8, 8)입니다.
* Returns:
  * numpy.ndarray: CLAHE가 적용된 이미지.    

* json    

      {
        "filter_name": "apply_clahe",
        "params": {
          "clip_limit": 1.0,
          "tile_grid_size": (8, 8)
        }
      }

## apply_unsharp_mask
* 이미지에 언샤프 마스크(Unsharp Masking)를 적용하여 선명도를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * blur_amount (float): 블러 강도를 조절하는 매개변수. 기본값은 2.5입니다.
* Returns:
  * numpy.ndarray: 언샤프 마스크가 적용된 이미지.

* json  
      
      {
        "filter_name": "apply_unsharp_mask",
        "params": {
          "blur_amount": 1
        }
      }

## apply_unsharp_mask2
* 이미지에 언샤프 마스크(Unsharp Masking)를 적용하여 선명도를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * blur_sigma (float): 블러 시그마 값. 기본값은 1.0입니다.
  * sharpen_strength (float): 언샤프 마스크 강도. 기본값은 1.5입니다.
* Returns:
  * numpy.ndarray: 언샤프 마스크가 적용된 이미지.

* json        

      {
        "filter_name": "apply_unsharp_mask2",
        "params": {
          "blur_sigma": 5,
          "sharpen_strength": 6
        }
      }

## stretch_histogram
* 이미지의 히스토그램을 스트레칭하여 대비를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 히스토그램 스트레칭이 적용된 이미지.

* json        

      {
        "filter_name": "stretch_histogram",
        "params": {}
      }

## denoize
* 이미지의 잡음을 제거합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 잡음이 제거된 이미지.

* json        

      {
        "filter_name": "denoize",
        "params": {}
      }

## enhance_gray
* 주어진 이미지를 흑백 이미지로 변환한 후 sharpen 및 brightness 조절을 수행합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * alpha (float): sharpen 강도를 조절하는 매개변수. 기본값은 1.5입니다.
  * beta (float): sharpen 강도를 조절하는 매개변수. 기본값은 -0.5입니다.
  * blur_amount (int): Gaussian blur 강도를 조절하는 매개변수. 기본값은 3입니다.
  * brightness (int): 밝기 조절을 위한 값 (0-100). 기본값은 0입니다.
  * blur_sigma (float): 블러 시그마 값. 기본값은 3.2입니다.
  * sharpen_strength (float): 언샤프 마스크 강도. 기본값은 1.0입니다.
* Returns:
  * numpy.ndarray: sharpen 및 brightness가 적용된 이미지.

* json        

      {
        "filter_name": "enhance_gray",
        "params": {
          "alpha": 1.5,
          "beta": -0.5,
          "blur_amount": 3,
          "brightness": 0,
          "blur_sigma": 3.2,
          "sharpen_strength": 1.0
        }
      }

## gaussian_blur
* 이미지에 가우시안 블러(Gaussian blur)를 적용하여 smoothing합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * kernel_size (int): 블러 커널 크기. 기본값은 0입니다.
  * blur_amount (float): 가우시안 블러 강도를 조절하는 매개변수. 기본값은 3입니다.
* Returns:
  * numpy.ndarray: 블러가 적용된 이미지.

* json        

      {
        "filter_name": "gaussian_blur",
        "params": {
          "kernel_size": 0,
          "blur_amount": 3.0
        }
      }

## equalize
* 이미지에 히스토그램 평활화(Histogram Equalization)를 적용하여 대비를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 히스토그램 평활화가 적용된 이미지.

* json        

      {
        "filter_name": "equalize",
        "params": {}
      }