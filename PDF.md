
Download WebDriver and PDF automatically

    if browser == "chrome":
        options = webdriver.ChromeOptions()
        prefs = {"plugins.always_open_pdf_externally": True, "download.default_directory": DEFAULT_PATH}
        options.add_experimental_option("prefs", prefs)
        driver = webdriver.Chrome(executable_path=ChromeDriverManager().install(), options=options)

    elif browser == "edge":
        options = EdgeOptions()
        options.use_chromium = True
        prefs = {"plugins.always_open_pdf_externally": True, "download.default_directory": DEFAULT_PATH}
        options.add_experimental_option("prefs", prefs)
        driver = Edge(executable_path=EdgeChromiumDriverManager(log_level=20).install(), options=options)

    elif browser == "firefox":
        profile = webdriver.FirefoxProfile()
        profile.set_preference("browser.download.dir", DEFAULT_PATH);
        profile.set_preference("browser.download.folderList", 2);
        profile.set_preference("browser.helperApps.neverAsk.saveToDisk", "application/pdf;");
        profile.set_preference("browser.download.manager.showWhenStarting", False);
        profile.set_preference("pdfjs.disabled", True);
        driver = webdriver.Firefox(executable_path=GeckoDriverManager().install(), firefox_profile=profile)

Read PDF using pdfminer


    from pdfminer.converter import TextConverter
    from pdfminer.layout import LAParams
    from pdfminer.pdfdocument import PDFDocument
    from pdfminer.pdfinterp import PDFResourceManager, PDFPageInterpreter  # process_pdf
    from pdfminer.pdfpage import PDFPage
    from pdfminer.pdfparser import PDFParser

    def get_content(self):

        # See documentation at https://pdfminersix.readthedocs.io/_/downloads/en/latest/pdf/
        output_string = StringIO()
        with open(self.pdf_path, mode='rb') as f:
            parser = PDFParser(f)
            doc = PDFDocument(parser)
            rsrcmgr = PDFResourceManager()

            device = TextConverter(rsrcmgr, output_string, laparams=LAParams())
            interpreter = PDFPageInterpreter(rsrcmgr, device)

            # Extract text
            for page in PDFPage.create_pages(doc):
                interpreter.process_page(page)

            # Get text from StringIO
            text = output_string.getvalue()

        return text
</java>