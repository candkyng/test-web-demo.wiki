 # File
Find the directory of current python file containing the code:

 `current_dir = os.path.dirname(__file__)`

Wait until file exists

    `class FileIsPresent(object):

        def __init__(self, path):
            self.path = path

        def __call__(self, driver):
            return os.path.isfile(self.path)`

     `WebDriverWait(self.driver, 60).until(FileIsPresent(filepath))`