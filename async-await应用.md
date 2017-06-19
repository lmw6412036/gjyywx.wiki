http请求采用axios

具体可查看[axios](http://www.npmjs.org/package/axios)

因此可在异步调用的地方采用promise方式，或async/await方式

```bash
例子
methods:{
  _getData(){
    axios.get("/member/get").then(()=>{
      //Todo code
    })
  },
 async _getList(){
   let list=await axios.get('/member/list');
   //Todo code
 }
}
```