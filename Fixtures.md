# Fixtures

## Fixtures are methods used to help find and manipulate webpage elements. The following are included in this template

## `element_exists`
### Looks for all occurrences of a given element and returns true if at least one is found. 
### Useful for parsing lists in a webpage.

## `wait_for_element_to_exist`
### Waits for an element to load into view. Can also be used to verify that an element is no longer displayed on a page. Returns a Boolean 
### Useful for pages with long load times or finicky elements.

## `find_element_with_wait`
### Most used and arguably most important method, is called by almost all other methods. Tries to Look for an element in a webpage and returns it as a Selenium WebElement. If element can't be found, it throws an exception.

## `find_element_and_send_keys`
### Sends keys to an editable elements. Can be sued to send keyboard commands as well as text using `Keys` from `selenium.webdriver.common.keys`. Can be used to clear out any element or append to end of existing text.

## `find_element_and_click`
### Finds an element and clicks on it. Simple

## `open_and_select_dropdown_by_text` and `open_and_select_dropdown_by_value`
### Both open dropdown menus and select an option from the list. Options can be found either by their text or HTML value. There are several other ways to select options but text and value are the most common and easiest to use.

## `does_text_match`
### Looks to see if the text contained in an element matches a given value. Returns a Boolean