# class 및 함수 설명
## TreeNode
* hierarchy tree에서 node를 정의하기 위한 class

## build_tree
* Build a tree structure from the given data and return the root nodes of the tree.

* Args:
  * data (List[Tuple]): List of tuples representing node data.
    * Each tuple should have the format (next_node_index, previous_node_index, first_child_index, parent_index).
  * removed_indices (List[int], optional): List of node indices to be excluded from the tree (default: None).

* Returns:
  * List[TreeNode]: List of root nodes of the tree.

## build_tree_structure
* Recursively build a tree structure in nested list format.

* Args:
  * node (TreeNode): Root node of the tree.

* Returns:
  * Union[int, List[Union[int, List]]]: Nested list representation of the tree.
    * If the node has no children, return the node index (int).
    * If the node has children, return a list containing the node index (int)
      * and a list of nested structures for its children.

## entire_tree_structure
* Get the entire tree structure after excluding specified removed indices.

* Args:
  * data (List[tuple]): List of tuples representing node data.
    * Each tuple should have the format (data_1, data_2, data_3, parent_index).
  * removed_indices (List[int], optional): List of node indices to be excluded from the tree (default: []).

* Returns:
  * Union[None, List[Union[int, List]]]: Nested list representation of the tree.
    - If the tree is empty or contains only removed nodes, return None.
    - If the tree has valid nodes, return a nested list representation of the tree.

# 사용 예시
## hierarchy 획득
```python
product, hierarchy, removed_indexs = auto_can_finder.draw_all_contours(white_image,
                                                                       BGR.GREEN,
                                                                       contour_shape=ContourMode.RECTANGLE,
                                                                       in_out_mode=ContourMode.INNER,
                                                                       min_contour_size=20,
                                                                       contour_index=True)
```

## 전체 트리 구조 출력
```python
tree_structure = entire_tree_structure(hierarchy[0], removed_indexs)
print(tree_structure)
```

## root만 추출
```python
roots = build_tree(hierarchy[0], removed_indexs)
root_list = []
for root in roots:
    root_list.append(root.index)
print(root_list)
```