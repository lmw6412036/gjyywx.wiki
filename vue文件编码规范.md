### import
import 的组件名：驼峰命名，首字母大写
```bash
例子
import {Msg, Loading, Toast} from "weui-for-vue"
```

### data，计算属性
节点名：驼峰命名，首字母小写
```bash
data(){
  return {
    show:false;
  }
},
computed:{
  showToast(){
    return true;
  }
}
```

### methods
* 初始化方法：驼峰命名，首字母小写，加“_”前缀
* 事件：驼峰命名，首字母小写，语义化命名
```bash
_getData(){},
formSub(){}
```
