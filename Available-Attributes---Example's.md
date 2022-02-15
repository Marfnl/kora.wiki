# Available Attributes
```py
ID = "id"
XPATH = "xpath"
LINK_TEXT = "link text"
PARTIAL_LINK_TEXT = "partial link text"
NAME = "name"
TAG_NAME = "tag name"
CLASS_NAME = "class name"
CSS_SELECTOR = "css selector"
```

## Example's single element
```py
= wd.find_element(By.ID,('body'))
= wd.find_element(By.XPATH,('body'))
= wd.find_element(By.LINK_TEXT,('body'))
= wd.find_element(By.PARTIAL_LINK_TEXT,('body'))
= wd.find_element(By.NAME,('body'))
= wd.find_element(By.TAG_NAME,('body'))
= wd.find_element(By.CLASS_NAME,('body'))
= wd.find_element(By.CSS_SELECTOR,('body'))
```

## Example's Multiple elements
```py
= wd.find_elements(By.ID,('body'))
= wd.find_elements(By.XPATH,('body'))
= wd.find_elements(By.LINK_TEXT,('body'))
= wd.find_elements(By.PARTIAL_LINK_TEXT,('body'))
= wd.find_elements(By.NAME,('body'))
= wd.find_elements(By.TAG_NAME,('body'))
= wd.find_elements(By.CLASS_NAME,('body'))
= wd.find_elements(By.CSS_SELECTOR,('body'))
```

But it can also be wrighten as
```py
= wd.find_element(By.ID,'body')
```

You can also use " instead of ' (not recomended)
```py
= wd.find_element(By.ID,"body")
= wd.find_element(By.ID,("body"))
```

For more info can be found at these links
https://selenium-python.readthedocs.io/locating-elements.html
https://selenium-python.readthedocs.io/api.html#locate-elements-by