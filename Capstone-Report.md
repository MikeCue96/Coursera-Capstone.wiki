# Opening a New Restaurant Near University of Toronto
_Miguel Cuellar_  
_IBM Applied Data Science Capstone_  
_September 4, 2018_  

![](https://www.theglobeandmail.com/ece-images/2ab/news/toronto/article37536943.ece/BINARY/image.jpg)  

### Introduction/Business Problem
Joe and Anna are two entrepreneurs who are looking into opening a new restaurant in Toronto. They would like the restaurant to be aimed at university students since they want to provide a fun environment for the youth. They already have the location of their new restaurant - a few blocks away from campus. However, they have not decided on what type of foods the new restaurant would serve. They have three options: Italian, Chinese, or Mexican. After executing a market study, they have discovered all three types of cuisine are equally demanded by young people in the area and, thus, Joe and Anna will have to rely on other factors to make a final decision. They would prefer to enter business with as few direct competitors as possible. So they need a data scientist to help them determine what their best option is.

### Data  

![](https://searchengineland.com/figz/wp-content/seloads/2014/07/foursquare-name-logo-ss-1920-800x450.jpg)

Data used for this project comes from Foursquare's API. Among other uses, this database is capable of providing a list of businesses near a given location and categorizing each business based on the service it provides. For this project, restaurants near University of Toronto will be extracted and used to determine what type of restaurant would be best for Joe and Anna to open, based on the level of competition.


### Methodology  

In order to help Joe and Anna solve their problem, I embarked in a journey of exploratory analysis. Using Foursquare's API, I surveyed the area surrounding University of Toronto, where Joe and Anna would open their new restaurant. Since they already had three options for the cuisine of their new establishment, I explored the area to find similar places. Utilizing Folium's capabilities on Jupyter Notebooks, I mapped Italian, Mexican, and Chinese restaurants, taking note on the number of establishments of each type, and then retrieving data on the ratings of such establishments. I also used Pandas to build dataframes that made numerical analysis possible, such as calculating average ratings per restaurant type in a radius of 800 meters from University of Toronto's campus. This I did in order to help answer Joe and Anna's questions about which cuisine they should choose their restaurant to be based on competition levels.

### Results

The study had two main types of results. First, it provided information on the number of direct competitors of each restaurant type (Italian, Mexican, and Chinese) in the area. The number of Chinese restaurants (10) was higher than the number of Italian and Mexican restaurants combined (7) - all in the same area with radius of 800 meters. Secondly, having discarded Chinese food as a viable option for Joe and Anna (given the number of competitors), the study provided information on the average ratings for Italian and Mexican restaurants, which were calculated to be 5.5 and 7.4, respectively.

### Discussion

We know from Joe and Anna that they would like to open a new restaurant that serves either Italian, Mexican, or Chinese food. They said they would make a final decision based on the competition levels among each type of restaurant in the area nearby University of Toronto (the lower the competition level, the better the prospect). In this study, I found that the lowest competition level in an area with radius = 800m surrounding UoT's campus belongs to restaurants serving Italian dishes. For this reason, I recommend that Joe and Anna decide on Italian cuisine as the best option for their new establishment.
 
### Conclusion

Joe and Anna have an important problem to solve: choosing the kind of food they would serve in their soon-to-open restaurant. A thorough study shows that the highest level of competition, in terms of number of restaurants, falls in Chinese cuisine - by a clear margin. Thus, Joe and Anna will further consider only two types of cuisine for their new restaurant: Italian and Mexican. Given these new options, it must be noted that Italian restaurants are more numerous than Mexican restaurants in the given area, but just slightly. Thus, it is important that Joe and Anna also consider the average quality of the two types of restaurants (as measured by reviews) before making a decision about what foods their new restaurant will serve. The study shows that Mexican restaurants already have good ratings given by customers (7.4 in average), while Italian restaurants' average rating is 5.5. What this means is that it will be more difficult to compete with Mexican restaurants than with Italian ones. For such reasons, Joe and Anna will most likely open a new Italian restaurant.