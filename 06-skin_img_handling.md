一些武器皮肤的图片不太适合图片粘贴，所以需要修改原视的皮肤图片，不然就会出现尴尬的bug

举个例子，掠夺的爪刀图片就有点问题
```
掠夺印象 爪刀 level0uuid:5ac106cd-45ef-a26f-2058-f382f20c64db
```
在valorant api的返回值里面，这个皮肤的图片是这样的

<img src="https://media.valorant-api.com/weaponskinlevels/5ac106cd-45ef-a26f-2058-f382f20c64db/displayicon.png" height="200px">

处理之后的商店图片就会是这样的，非常难受

<img src="https://user-images.githubusercontent.com/87506951/211711616-5d66644c-726a-44a2-93f3-c756c6c56e20.png" height="600px">

所以需要我们在photoshop里面把这个图片的原图进行旋转，改成一个横平竖直的长方形，再让bot来处理

<img src="https://img.kookapp.cn/assets/2022-09/mRdiLpcb1K0dw08c.png" height="200px">

此时画出来的图片就正常多了

![image](https://user-images.githubusercontent.com/87506951/211715183-aabb6df8-c668-4a9c-b7a6-abe406a69b5e.png)

除了掠夺爪刀以外，下面列出4个不好处理的皮肤图片，修改PIL画图代码，只要能适配好这几个图片，其他就问题不大

```json
{
  "SkinsPanelLayout":{
    "SingleItemOffers":[
       "4875e120-4d7d-aa2a-71c5-c0851c4af00d",
       "5ac106cd-45ef-a26f-2058-f382f20c64db",
       "c7695ce7-4fc9-1c79-64b3-8c8f9e21571c",
       "f35f6e13-4b7b-da38-c0de-5c91fffd584b"
    ],
    "SingleItemOffersRemainingDurationInSeconds":60193
  }
}
```
