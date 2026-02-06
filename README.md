> 这是一个运行在cloudflare workers 上的博客程序,使用 cloudflare KV作为数据库,无其他依赖.
兼容静态博客的速度,以及动态博客的灵活性,方便搭建不折腾.很稳定
演示地址: [https://we.521055.xyz](https://we.521055.xyz "cf-blog演示站点")

### 源码 站点: [@海量源码站](https://vx.7521888.xyz "")
# 主要特点
* 使用workers提供的KV作为数据库
* 使用cloudflare缓存html来降低KV的读写
* 所有html页面均为缓存,可达到静态博客的速度
* 使用KV作为数据库,可达到wordpress的灵活性
* 后台使用markdown语法,方便快捷
* 一键发布(页面重构+缓存清理)

# 承载能力
 * KV基本不存在瓶颈,因为使用了缓存,读写很少
 * 唯一瓶颈是 workers的日访问量10w,大约能承受2万IP /日
 * 文章数:1G存储空间,几万篇问题不大

# 部署步骤
  这里没有实时预览真难受,搭建教程见以下合集内容,敬请关注 [https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzcwMzAyNjU2MA==&action=getalbum&album_id=4335675377444978694#wechat_redirect](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzcwMzAyNjU2MA==&action=getalbum&album_id=4335675377444978694#wechat_redirect "")

# 更新日志

> 公众号：許知億
  
## 最近更新(2026-2-4)
* 2026-2-4:    搭建演示站点





### 前端演示:  https://we.521055.xyz 




## 捐赠

如果你觉的本项目帮到你了，还请资持一下作者

* 
