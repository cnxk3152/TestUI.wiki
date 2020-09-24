Welcome to the TestUI wiki!  
AirTest需求介绍  
windows版本，可以直接使用，无需安装 python
poco辅助窗  
poco是通过元素本身的属性来定位元素，常用的API如下：  
attr(‘type’)：提取指定元素属性为type的值  
get_text()： 提取指定元素的文本内容  
attr(‘text’)： 通过给定的属性名检索ui元素的属性。如果属性不存在，则返回none（属性有visible、text、type、pos、size、name等）  
exists()：判断指定元素是否在当前屏幕上存在，存在true、不存在false  
click()： 点击事件，可使用click(center)、click([0.5,0.5])、focus([0.5,0.5]).click()来点击控件中心位置  
rclick()：右键点击  
double_click()：双击操作  
long_click()：长按操作  
swipe：滑动事件，如：swipe([0.2, -0.2], duration=1)以45度角滑动，持续1秒钟  
drag：拖拽事件，如：poco(text=‘需要拖动位置’).drag_to(poco(text=‘目标位置’))  
focus (local positioning)：局部定位，如：poco(‘控件地址’).focus(‘center’).click()点击控件中间位置  
wait：等待事件，如：poco(‘控件地址’).wait(2).click() 控件出现就点击，最多等待2秒  

Poco对平台的技持
Unity,Android,ios,UE4,windows cocos2x等，已验证unity,android,windows<不完善，有些应用不能定位>
