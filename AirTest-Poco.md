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

###  pytesseract      
① G.DEVICE.snapshot() ，对当前设备画面进行截图并保存在内存中。  

② crop_image() ，局部截图的方法，需要传入俩个参数，一个是内存中的截图，就像这里的 screen ，另一个是截取偏移 [x_min, y_min, x_max ,y_max] 。  

③ Image.open() ，用来直接读取给定路径指向的图片  

④ image_to_string() ，用来解析图片中的文字  

from PIL import Image  
import pytesseract  

局部截图  
screen = G.DEVICE.snapshot()  
local = aircv.crop_image(screen,(132,58,380,126))  

保存局部截图到指定文件夹中  
pil_image = cv2_2_pil(local)  
pil_image.save(“D:/test/score0.png”, quality=99, optimize=True)  

读取截图并识别截图中的文字  
image = Image.open(r’D:/test/score0.png’)  
text = pytesseract.image_to_string(image)  
print("-----------初始数据为--------------")  
print(text)  

识别验证码  
image2 = Image.open(r’D:/test/7364.jpg’)  
text2 = pytesseract.image_to_string(image2)  
print("-----------验证码为--------------")  
print(text2)  
log(“验证码为：”+text2)  

识别中文  
image3 = Image.open(r’D:/test/3.png’)  
text3 = pytesseract.image_to_string(image3,lang=‘chi_sim’)  
print("-----------识别出来的文字为：--------------")  
print(text3)  
log(“识别出来的文字为：”+text3)  