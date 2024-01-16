# process_image
* 주어진 이미지에 여러 이미지 처리 함수를 순차적으로 적용합니다.
* json         
```json
{
  "음식물 이름": {
    "functions": [
      {
        "filter_name": "함수 이름",
        "params": {
          "파라미터 이름": "입력 값"
        }
      }
    ]
  }
}
```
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
```json
      {
        "filter_name": "apply_clahe",
        "params": {
          "clip_limit": 1.0,
          "tile_grid_size": [8, 8]
        }
      }
```
## apply_unsharp_mask
* 이미지에 언샤프 마스크(Unsharp Masking)를 적용하여 선명도를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * blur_amount (float): 블러 강도를 조절하는 매개변수. 기본값은 2.5입니다.
* Returns:
  * numpy.ndarray: 언샤프 마스크가 적용된 이미지.

* json  
```json
      {
        "filter_name": "apply_unsharp_mask",
        "params": {
          "blur_amount": 1
        }
      }
```
## apply_unsharp_mask2
* 이미지에 언샤프 마스크(Unsharp Masking)를 적용하여 선명도를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * blur_sigma (float): 블러 시그마 값. 기본값은 1.0입니다.
  * sharpen_strength (float): 언샤프 마스크 강도. 기본값은 1.5입니다.
* Returns:
  * numpy.ndarray: 언샤프 마스크가 적용된 이미지.

* json        
```json
      {
        "filter_name": "apply_unsharp_mask2",
        "params": {
          "blur_sigma": 5,
          "sharpen_strength": 6
        }
      }
```
## stretch_histogram
* 이미지의 히스토그램을 스트레칭하여 대비를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 히스토그램 스트레칭이 적용된 이미지.

* json        
```json
      {
        "filter_name": "stretch_histogram",
        "params": {}
      }
```
## denoize
* 이미지의 잡음을 제거합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 잡음이 제거된 이미지.

* json        
```json
      {
        "filter_name": "denoize",
        "params": {}
      }
```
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
```json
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
```
## gaussian_blur
* 이미지에 가우시안 블러(Gaussian blur)를 적용하여 smoothing합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * kernel_size (int): 블러 커널 크기. 기본값은 0입니다.
  * blur_amount (float): 가우시안 블러 강도를 조절하는 매개변수. 기본값은 3입니다.
* Returns:
  * numpy.ndarray: 블러가 적용된 이미지.

* json        
```json
      {
        "filter_name": "gaussian_blur",
        "params": {
          "kernel_size": 0,
          "blur_amount": 3.0
        }
      }
```
## equalize
* 이미지에 히스토그램 평활화(Histogram Equalization)를 적용하여 대비를 향상시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 히스토그램 평활화가 적용된 이미지.

* json        
```json
      {
        "filter_name": "equalize",
        "params": {}
      }
```
## convert_scale
* 이미지의 스케일을 조정하고 밝기를 변경합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * alpha (float): 스케일 매개변수. 기본값은 1.5입니다.
  * beta (float): 밝기 매개변수. 기본값은 30입니다.
* Returns:
  * numpy.ndarray: 스케일과 밝기가 조정된 이미지.

* json        
```json
      {
        "filter_name": "convert_scale",
        "params": {
          "alpha": 1.5,
          "beta": 30
        }
      }
```
## adjust_gamma
* 이미지의 감마값을 조정하여 밝기를 변경합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * gamma (float): 조정할 감마값. 기본값은 1.0입니다.
* Returns:
  * numpy.ndarray: 감마값이 조정된 이미지.

* json        
```json
      {
        "filter_name": "adjust_gamma",
        "params": {
          "gamma": 1.0
        }
      }
```
## get_image_brightness
* 주어진 이미지의 밝기를 계산합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * float: 이미지의 평균 밝기.

* json        
```json
      {
        "filter_name": "get_image_brightness",
        "params": {}
      }
```
## auto_adjust_gamma
* 주어진 이미지의 감마값과 밝기를 자동으로 조정합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * target_brightness (int): 목표 밝기. 기본값은 128입니다.
  * target_gamma (float): 목표 감마값. 기본값은 2.5입니다.
  * max_iterations (int): 최대 반복 횟수. 기본값은 10입니다.
* Returns:
  * numpy.ndarray: 감마값과 밝기가 조정된 이미지.

* json        
```json
      {
        "filter_name": "auto_adjust_gamma",
        "params": {
          "target_brightness": 128,
          "target_gamma": 2.5,
          "max_iterations": 10,
        }
      }
```
## set_target_brightness
* 주어진 이미지의 목표 밝기를 설정합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * target_brightness (float): 목표 밝기.
* Returns:
  * numpy.ndarray: 밝기가 조정된 이미지.

* json        
```json
      {
        "filter_name": "set_target_brightness",
        "params": {
          "target_brightness": 128
        }
      }
```
## text_filter
* 주어진 이미지에 텍스트 필터를 적용하여 뚜렷한 글자를 얻습니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * kernel_size (int): 커널 크기. 기본값은 5입니다.
  * blur_amount (float): 블러 강도를 조절하는 매개변수. 기본값은 0입니다.
  * alpha (float): 원본 이미지와 흐린 이미지의 가중치 조절 매개변수. 기본값은 1.5입니다.
  * beta (float): 원본 이미지와 흐린 이미지의 가중치 조절 매개변수. 기본값은 -0.5입니다.
  * gamma (float): 밝기 조절 매개변수. 기본값은 0입니다.
* Returns:
  * numpy.ndarray: 텍스트 필터가 적용된 이미지.

* json        
```json
      {
        "filter_name": "text_filter",
        "params": {
          "kernel_size": 5,
          "blur_amount": 0,
          "alpha": 1.5,
          "beta": -0.5,
          "gamma": 0
        }
      }
```
## remove_background
* 주어진 이미지의 배경을 제거합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 배경이 제거된 이미지.

* json        
```json
      {
        "filter_name": "remove_background",
        "params": {}
      }
```
## color_inversion
* 주어진 이미지의 색상을 반전시킵니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
* Returns:
  * numpy.ndarray: 색상이 반전된 이미지.

* json        
```json
      {
        "filter_name": "color_inversion",
        "params": {}
      }
```
## filter_dark_pixels
* 주어진 이미지에서 일정 밝기 이하인 픽셀을 필터링합니다.
* Parameters:
  * image (numpy.ndarray): 입력 이미지.
  * threshold (int): 밝기 기준값.
* Returns:
  * numpy.ndarray: 필터링된 이미지.

* json        
```json
      {
        "filter_name": "filter_dark_pixels",
        "params": {
          "threshold": 128
        }
      }
```
## cvtColor
* Convert the color space of the input image using OpenCV's cvtColor function.
* Args:
  * image (np.ndarray): The image data as a NumPy array.
  * mode (int): The color conversion code (e.g., cv2.COLOR_BGR2GRAY).        
    * Enumerations: https://docs.opencv.org/3.4/d8/d01/group__imgproc__color__conversions.html
* Returns:
  * np.ndarray: The converted image as a NumPy array.

* json        
```json
      {
        "filter_name": "cvtColor",
        "params": {
          "mode": "cv2.COLOR_BGR2GRAY"
        }
      }
```

## apply_sharpening_filter
* Apply a sharpening filter to an input image using the specified kernel.
* Args:
    * image (np.ndarray): The input image as a NumPy array.
    * kernel_type (int): The type of sharpening kernel to use.

     ```
        {
            1: np.array([[-1, -1, -1], [-1, 9, -1], [-1, -1, -1]]),   # 언샤프 마스크 필터
            2: np.array(
                [[0, -1, 0], [-1, laplacian_force, -1], [0, -1, 0]]
            ),                                                        # 라플라시안 필터
            3: np.array([[1, 1, 1], [1, 1, 1], [1, 1, 1]]) / 9.0,     # 평균 필터
            4: np.array([[1, 2, 1], [2, 4, 2], [1, 2, 1]]) / 16.0,    # 가우시안 필터
            5: np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]]),        # sobel_x
            6: np.array([[-1, -2, -1], [0, 0, 0], [1, 2, 1]]),        # sobel_y
            7: np.array([[-2, -1, 0], [-1, 1, 1], [0, 1, 2]]),        # 엠보싱 필터
            8: np.array([[-1, 0, -1], [0, 7, 0], [-1, 0, -1]]) / 3,   # 초점 필터
            9: np.array([[1, -1, 1], [-1, 7, -1], [1, -1, 1]]) / 6,   # 평균 + 언샤프 필터
            10: np.array([[-1, 1, -1], [1, 7, 1], [-1, 1, -1]]) / 6,  # 평균 + 초점 필터
        }
    ```          
          
    * append_kernel (bool, optional): If True, appends the new_kernel to the filter before applying. Defaults to False.
    * new_kernel (np.ndarray or list, optional): A custom sharpening kernel to use. Required if append_kernel is True.
    * divide (float, optional): Value to divide the kernel by.

* Returns:
     * np.ndarray: The sharpened image as a NumPy array.
* Raises:
    * ValueError: If 'append_kernel' is True but 'new_kernel' is not provided or is not a numpy array.

* json        
```json
      {
        "filter_name": "apply_sharpening_filter",
        "params": {
          "kernel_type": 2,
          "append_kernel": "True",
          "new_kernel": [[0, -1, 0], [-1, 5, -1], [0, -1, 0]],
          "divide": 1.0
        }
      }
```