# Added page
A page is added to the application. The page can be reached by a new 'home' icon in the header. The page is the start page on application start _if_ the onboarding has been completed. If the back-link icon is present the 'home' icon is displayed next to it.

![image](https://user-images.githubusercontent.com/11724954/119452260-6e385000-bd36-11eb-8f11-57308ef53fee.png)
![image](https://user-images.githubusercontent.com/11724954/119452277-74c6c780-bd36-11eb-9843-1cec746f28d5.png)

# Added attribute
An attribute is added to offers: 'tags'

Tags are indexed in offer search, and will be used to store several search terms in the same string: 'food hamburger shakes fries' 

# Page content 

![image](https://user-images.githubusercontent.com/11724954/119452527-c2dbcb00-bd36-11eb-84cf-f5669de8cdf3.png)

The page consist of a html-rendered content block, saved as an option in the client_apps_config table, and a list of offers.

The selection of offers in this list is dependent on another option, a string ( also saved as an option client_apps_config table). And the list would have the same offers as if one where to perform a search on that string, so basically perform a search on the stored string and display the results.

The page will be used to highlight offers in a certain segment or theme, and the content and string will be updated periodically.
