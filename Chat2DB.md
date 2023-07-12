## 常见问题

### Q: 前端页面白屏
  A: 因为一些前端本地存储的值，导致新老版本不兼容，可以尝试打开控制台清除localstorage，`后续版本再v2.0.2出现不兼容的情况，我们会自动清除前端本地存储内容`。

### Q: 前端运行yarn安装依赖，卡在Electron无响应
  A: 1. 可以尝试修改镜像  2.修改.npmrc中Electron镜像地址（[参考文章](https://www.cnblogs.com/makalochen/p/16154510.html#%E8%A7%A3%E5%86%B3%E5%8A%9E%E6%B3%95)）