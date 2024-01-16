## CjhImage
* Calculate the Log-Linear Look-Up Table (LUT)
* applies Log-Linear transformation to each channel of the input image

## [ImageProcessor](https://github.com/nextlab-ai/image_preprocessing/wiki/ImageProcessor)
* 이미지 전처리 함수 모음 class

## SharpeningFilter(laplacian_force:float=5)
* A class for applying various filters to images.
        
* Attributes:
    kernels (dict): A dictionary of filter kernels.
        Keys represent kernel types, and values are numpy arrays defining the kernels.

* Methods:
    * add_kernel(kernel_type, kernel): Add a new filter kernel to the dictionary.
    * get_kernels(): Get the dictionary of filter kernels.
    * formatted_kernels(): Get a formatted string representation of the filter kernels.
    * apply_filter(image, kernel_type): Apply a specified filter kernel to an image.

*  Example:        
```Python
filter = SharpeningFilter()
new_kernel = np.array([[0, -2, 0], [-2, 11, -2], [0, -2, 0]])
filter.add_kernel(4, new_kernel)
kernels = filter.get_kernels()
formatted_kernels = filter.formatted_kernels()
sharpened_image = filter.apply_filter(image, kernel_type)
```