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

# 이미지 전처리 함수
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
