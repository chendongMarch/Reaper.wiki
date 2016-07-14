#数据库设计

##共有三个数据库———>全部专辑,推荐专辑,专辑详情

###全部专辑WholeAlbum
```
_id: 主键id
album_desc":该专辑的描述
album_link": 指向该专辑的link,每个专辑这个也是唯一的
key_words": 关键字,用' ,'分割的字符串
album_cover": 专辑的封面
time_stamp": 时间戳
```

###推荐专辑RecommendAlbum
```
_id: 主键id
album_desc":该专辑的描述
album_link": 指向该专辑的link,每个专辑这个也是唯一的
album_type: 该专辑的类型(all,new,xinggan,shaonv,swmt,mrxt,wmxz,wallpaper)
album_cover": 专辑的封面time_stamp": 时间戳
```


###推荐专辑AlbumDetail
```
_id: 主键id
width":图片的宽度,用来实现瀑布流
height":图片的高度,用来实现瀑布流
album_link":指向所在专辑的link,多个专辑详情指向同一个link
photo_src":详情的图片的链接time_stamp":时间戳
```
