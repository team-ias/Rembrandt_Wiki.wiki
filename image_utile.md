# 전해져 내려오는 코드 정리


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

### resize_image
* 주어진 이미지를 지정된 너비와 높이로 조정
* **`(source_image: np.ndarray, width: int, height: int) -> np.ndarray`**

### center_crop_and_resize
* 주어진 이미지를 중앙 기준으로 크롭하고 리사이즈합니다.
* **`(image: np.ndarray, image_size: int, crop_padding: int = 32) -> np.ndarray`**

### pil_to_cv2
* PIL Image(RGB)을 NumPy 배열(BGR)로 변환합니다.
* **`(pil_image: Image.Image) -> np.ndarray`**

### cv2_to_pil
* NumPy 배열(BGR)을 PIL Image(RGB)로 변환합니다.
* **`(cv2_image: np.ndarray) -> Image.Image`**

### encode_base64_np
* NumPy 배열을 Base64로 인코딩합니다.
* **`(image_np: np.ndarray) -> str`**

### decode_base64_np
* Base64로 인코딩된 이미지를 NumPy 배열로 디코딩합니다.
* **`(jpg_as_text: str) -> np.ndarray`**

### decode_base64
* Base64로 인코딩된 이미지를 디코딩하여 PIL 이미지로 반환합니다.
* **`(img_base64: str) -> Image.Image`**

### encode_base64
* PIL.Image 또는 numpy 이미지를 Base64로 인코딩합니다.
* **`(image) -> str`**

### encode_base64_from_file
* 파일에서 이미지를 읽어 Base64로 인코딩합니다.
* **`(file_path: str) -> str`**

### clone_image
* 이미지를 복제하여 새로운 이미지를 생성합니다.
* **`(img: Image.Image) -> Image.Image`**

### image_to_bytes
* 이미지를 바이트열로 변환합니다.
* **`(image) -> bytes`**

### expand_box
* 박스 정보를 주어진 마진 값만큼 확장합니다.
* **`(box, margin, img_width=None, img_height=None)`**

### crop_image
* 이미지를 주어진 박스 좌표로 자릅니다.
* **`(image_np: np.ndarray, box: dict) -> np.ndarray`**

### imwrite
* 이미지를 파일로 저장합니다.
* **`(file_path: str, img: np.ndarray, params=None)`**

### imread
* 파일 경로에서 이미지를 읽어옵니다.
* **`file_path: str) -> np.ndarray`**

### imshow
* Display an image using OpenCV's imshow function.
* **`(image_title: str, image: np.ndarray) -> None`**

### get_image_hash
* 이미지의 해시 값을 가져옵니다.
* **`(img_path: str) -> str`**

### korean_text
* 한글 텍스트를 이미지에 그리는 함수입니다.
* **`(cv2_image: np.ndarray, infer_text: str, font_size: float, text_x: int = 0, text_y: int = 0, background_color: tuple = None, font_path: str = 'BMJUA_ttf.ttf') -> np.ndarray`**
