主页(home page)	<br>
接口:/home 、 /home?id={id}<br>
ResultMap:{“Status”:1or 0,”Like”:GameInfo[6],”Game”:GameInfo[6],”Article:ArticleInfo[6]}<br>

游戏内容页(game page)<br>
接口：/game/{id}<br>
ResultMap:{“Status”:1 or 0,”Game”:GameInfo,”About:”ArticleInfo[2]}<br>


游戏搜索页面(game search)	<br>
接口：/game<br>
ResultMap:{“Status”:1 or 0,”Key”:{“Platform”:Context[],”Type”:Context[],”Net”:Context[],”
Time”:Context[],”Language”:Context[]},”Game”:GameInfo[]}<br>

游戏搜索页面(game search)<br>	
接口：/game?Platform={}&Type={}&Net={}&Time={}&Language={}<br>
备注：筛选项<br>
ResultMap:{“Status”:1 or 0,”Key”:{“Platform”:Context[],”Type”:Context[],”Net”:Context[],”
Time”:Context[],”Language”:Context[]},”Game”:GameInfo[]}<br>

文章搜索页面(article search)<br>	
接口:/article<br>
ResultMap:{Status”:1 or 0,”Key”:{“Type”:Context[],”Time”:Context[]},”Article”:ArticleInfo[]}<br>

文章搜索页面(article search)<br>
接口:/article?Type={}&Time={}<br>
备注：筛选项<br>
ResultMap:{Status”:1 or 0,”Key”:{“Type”:Context[],”Time”:Context[]},”Article”:ArticleInfo[]}<br>

用户投稿页(publish page)<br>
接口:/publish<br>	
POST表单     //这里再议<br>	
ResultMap:{“Status”1 or 0,”}<br>	

编辑添加游戏基本信息(add game)<br>		
接口:/addgame<br>	
POST表单     //这里再议<br>	
ResultMap:{Status”:1 or 0,”}<br>	
