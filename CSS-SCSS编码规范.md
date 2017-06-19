# css/scss
### 变量名
驼峰命名，首字母小写
```bash
例子
$colors:(
  main:#09BB07,
  bg:#f8f8f8,
  border:#e5e5e5
);
```

###类名，id名
语义化命名，“-”分割，不要太长，英文单词可简写
```bash
例子
<div class="weui-btn consult-submit"></div>
```

### 基础样式
>1. base.scss 定义原子化样式，scss全局变量及其派生的原子化样式，
>2. common.scss 定义全局mixin，函数及其派生的基础样式
>3. font.scss 字体库设置