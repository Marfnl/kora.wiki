# Welcome to the Selenium updated kora wiki!

### See the available code examples inside the side menu.

## To get started use:

```py
#Installing kora.selenium
!pip install git+git://github.com/Marfnl/kora.git -q
from kora.selenium import WD,By,Keys,WebDriverWait,EC

# Create new instance of ChromeDriver
wd = WD()

#Instance go to: https://yourdomain.com
wd.get("https://yourdomain.com")


```Add your code here```


#stops webdriver Instance
wd.quit()
