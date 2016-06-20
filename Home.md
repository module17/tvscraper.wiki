# TODO

* Implement current timestamp in request
* Caching of html requested within same TIME block
* Implement arguments to control how many time blocks are displayed
* Implement ANSI colors for bash
* Flush output after each html request
* ~~Build parsers for each step of the provider selection flow (http://tvpassport.com/provider_search.shtml)~~
* ~~Implement yaml configuration files~~
* ~~First-time run of the application will start provider selection flow~~
* ~~Prompt for user input after each step~~ and record to yaml file
* Implement configurable channel hide list based on channel number
* Make content within braces dimmer ie. (17mins), (11:00)
* ~~Use cURL~~ instead of file_get_contents()

# Bugs

* [Some listings appear as an empty string with (0mins)](https://github.com/module17/tvscraper/issues/1)