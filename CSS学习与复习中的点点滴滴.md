### 关于position（参考：https://developer.mozilla.org/zh-CN/docs/Web/CSS/position）
1. 对于默认值static，设置top、right、left、bottom以及z-index是无效的；
2. 当设置为relative时，元素先放在未添加定位时的位置，在不改变页面布局的前提下调整该元素的位置，会在此元素未添加定位时的位置留下空白（position:relative 对 table-*-group, table-row, table-column, table-cell, table-caption 元素无效）；
3. 当设置为absolute时，通过指定元素相对于最近的非static定位祖先元素的偏移，来确定元素位置（元素会被移出正常文档流，并不为元素预留空间，绝对定位的元素可以设置外边距（margins），且不会与其他边距合并）；
4. 当设置为fixed时，元素相对于屏幕视口（viewport）的位置来指定元素的位置，元素的位置在屏幕滚动时不会改变；（元素会被移出正常文档流，fixed 属性会创建新的层叠上下文。当元素祖先的 transform, perspective 或 filter 属性非 none 时，容器由视口改为该祖先）；
5. 当设置为sticky时，元素根据正常文档流进行定位，然后相对它的最近滚动祖先元素进行定位，一个sticky元素会固定在离它最近的一个拥有滚动机制（overflow 是 hidden, scroll, auto, 或 overlay时）。
