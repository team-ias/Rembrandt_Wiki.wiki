## color_filter
* Apply color filters to the input image.
* Args:
  * image (np.ndarray): Input image.
  * filters (list): List of dictionaries containing filter parameters.
    * Each dictionary should contain 'lower' and 'upper' keys representing
    * the lower and upper bounds of the filter range respectively.
* Returns:
  * dict: Dictionary containing masked images for each filter.
    * The keys represent the filter index, and the values represent the masked image.

```python
config_file = 'contour_config.json'
section_name = 'find_missing_product'
auto_can_finder = AutoContourFinder(config_file, section_name)
filters = [
            {'lower': np.array([0, 0, 0]), 'upper': np.array([0, 50, 0])},  # 검은색 필터
            {'lower': np.array([0, 0, 0]), 'upper': np.array([0, 255, 0])},  # 회색 필터
            {'lower': np.array([0, 240, 0]), 'upper': np.array([0, 255, 0])},  # 흰색 필터
        ]
filtered_images = auto_can_finder.auto_preprocess(test_image, filters)

# 검은색 결과 이미지
black_image = filtered_images[0]
# 회색 결과 이미지
gray_image = filtered_images[1]
# 흰색 결과 이미지
white_image = filtered_images[2]
```

## auto_preprocess
* Apply image processing steps and color filters to the input image.
* Args:
  * image (np.ndarray): Input image.
  * filters (list): List of dictionaries containing filter parameters.
    * Each dictionary should contain 'lower' and 'upper' keys representing
    * the lower and upper bounds of the filter range respectively.\n
* Returns:
 * dict: Dictionary containing masked images for each filter.
     * The keys represent the filter index, and the values represent the masked image.

## auto_product_contour
* Find the product contour in the input image and extract its coordinates.
* Args:
  * image (np.ndarray): Input image.
  * contour_color (tuple, optional): Color of the contour in BGR format (default: (0, 255, 0)).
  * epsilon (float, optional): 작을수록 원본과 비슷하게 근사화 (default: 0.01)
  * save_txt_path (str, optional): File path to save the coordinates (default: None).
  * in_out_mode (str, optional): Choose the contour mode ('inner' or 'outer') (default: 'inner').
  * contour_shape (str, optional): Contour detection mode: 'rectangle', 'ellipse', 'polygon', 'original' (default: 'original').
  * original (bool, optional): Whether the image is the original image or not (default: False)
    * True: White background & black object
    * False: Black background & white object
* Returns:
  * np.ndarray: Image with the product contour drawn.
  * tuple: Contour points for each mode (rectangle, ellipse, polygon, original).

## draw_all_contours
* Find and draw all contours in the input image.
* Args:
  * image (np.ndarray): Input image.
  * contour_color (tuple, optional): Color of the contours in BGR format (default: (0, 255, 0)).
  * in_out_mode (str, optional): Choose the contour mode ('inner' or 'outer') (default: 'inner').
  * contour_shape (str, optional): Contour detection mode: 'rectangle', 'ellipse', 'polygon', 'original' (default: 'original').
  * min_contour_size (float, optional): Minimum size (area) of contours to be drawn (default: 100.0).
  * max_contour_size (float, optional): Maximum size (area) of contours to be drawn (default: 100.0).
  * epsilon (float, optional): 작을수록 원본과 비슷하게 근사화, polygon에서 사용 (default: 0.01)
  * original (bool, optional): Whether the image is the original image or not (default: False)\n
    * True: White background & black object\n
    * False: Black background & white object
  * contour_index (bool, optional): contour 번호 표시 여부
* Returns:
  * np.ndarray: Image with all the contours drawn.

## 위의 함수들을 작동하게 만드는 함수들
### draw_rectangle_contour
* Draw a rectangle bounding the contour on the image.
* Args:
  * image (np.ndarray): Input image.
  * contour (np.ndarray): Contour to be drawn.
  * color (tuple): Color of the contour in BGR format.
* Returns:
  * np.ndarray: Image with the contour drawn.

### draw_ellipse_contour
* Draw an ellipse bounding the contour on the image.
* Args:
  * image (np.ndarray): Input image.
  * contour (np.ndarray): Contour to be drawn.
  * color (tuple): Color of the contour in BGR format.
* Returns:
  * np.ndarray: Image with the contour drawn.

### draw_polygon_contour
* Approximate the contour with a polygon and draw it on the image.
* Args:
  * image (np.ndarray): Input image.
  * contour (np.ndarray): Contour to be drawn.
  * color (tuple): Color of the contour in BGR format.
  * epsilon (float): Parameter controlling the approximation accuracy.
* Returns:
  * np.ndarray: Image with the contour drawn.

### draw_original_contour
* Draw the original contour on the image.
* Args:
  * image (np.ndarray): Input image.
  * contour (np.ndarray): Contour to be drawn.
  * color (tuple): Color of the contour in BGR format.
* Returns:
  * np.ndarray: Image with the contour drawn.

### get_contour_points
* Extract the coordinates of the contour.
* Args:
  * contour (np.ndarray): Contour.
* Returns:
  * list: List of contour points.

### save_contour_coordinates
* Save the contour coordinates to a text file.
* Args:
  * contour_points (list): List of contour points.
  * save_txt_path (str): File path to save the coordinates.