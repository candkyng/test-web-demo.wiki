 # File
Find the directory of current python file containing the code:

 `current_dir = os.path.dirname(__file__)`


`import os

from selenium.webdriver import ActionChains
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.wait import WebDriverWait


# Custom Expected Condition
class FileIsPresent(object):

    def __init__(self, path):
        self.path = path

    def __call__(self, driver):
        return os.path.isfile(self.path)`