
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