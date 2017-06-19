### store
actions,mutactions,getters采用表达式属性名，大小写均可，“_”区分模块
```bash
例子
const news_list = "news_list"
const news_list_total = "news_list_total"

export default {
  state: {
    list: []
  },
  mutations: {
    [news_list](state, payload){
      state.t = state.t + payload;
    }
  },
  actions: {
    [news_list]({commit}, payload){
      commit(news_list, payload);
    }
  },
  getters: {
    [news_list_total](state){
      return state.t + 2;
    }
  }
}
```