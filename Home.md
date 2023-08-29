# Project Summary 

For our project, we chose to explore California house data by block. We used data from Kaggle (the full dataset is linked [here](https://www.kaggle.com/datasets/shibumohapatra/house-price)). Throughout our project, we learned a lot about how to use a database in various new ways: performing analytics, creating maps, running complex queries, and using various coding languages to enhance our project. For our final milestone, we completed the project enhancements section (Task 2) via an interactive webpage as well as graphs and visualizations. We completed the query analysis (Task 1) via mySQL (featured on Queries section of our wiki). We used React to construct our page, as well as Python to perform analytics. Our final project page holds an interactive map the user can use to visualize California housing information. They can filter by various attributes from our dataset, such as median house value and ocean proximity. The user can also filter by areas in California (Northern, Central, and Southern) for ease of viewing. Our web page also features an analytical section which highlights our findings from our graphical analysis process. 

# Dataset Information 

Our full dataset, acquired from Kaggle, is linked [here](https://www.kaggle.com/datasets/shibumohapatra/house-price). The data features the following information:

* `longitude`: Longitude value for the block in California, USA
* `latitude`: Latitude value for the block in California, USA
* `housing_median_age`: Median age of the house in the block
* `total_rooms`: Count of the total number of rooms (excluding bedrooms) in all houses in the block
* `total_bedrooms`:  Count of the total number of bedrooms in all houses in the block
* `population`:  Count of the total number of population in the block
* `households`: Count of the total number of households in the block
* `median_income`: Median of the total household income of all the houses in the block
* `ocean_proximity`: Type of the landscape of the block [ Unique Values : 'NEAR BAY', '<1H OCEAN', 'INLAND', 'NEAR OCEAN', 'ISLAND' 
* `median_house_value`: Median of the household prices of all the houses in the block


# **Milestone 1**

Dataset chosen: [Link to dataset](https://www.kaggle.com/datasets/shibumohapatra/house-price)

**File:**
[cs61FinalDataset.csv](https://github.com/sofiapjayaswal/cs61/files/12166481/cs61FinalDataset.csv)

**Example Questions**
1. Does ocean proximity or total rooms/bedrooms play a more significant role in the house value? Or are ocean proximity and total rooms/bedrooms directly related (are bigger houses located closer by the ocean)?

2. In comparing the age of houses and total rooms, what relationship can we draw between the decade houses are built versus the size of the building?

3. What conclusions can we draw in analyzing total rooms and bedrooms, number of households on the block, and median income? Does this show that richer neighborhoods have less houses because they are larger?

4. What is the average population density (households per person) of blocks in California? Do more wealthy neighborhoods have a lower population density?

# **Milestone 2**

**ERD screenshot:**. 

<img width="955" alt="Screenshot 2023-08-06 at 10 05 44 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/a7d703e8-dd5d-47d7-bd65-a005c8d1fb0c">

**[Link to .mwb file (in repository)](https://github.com/sofiapjayaswal/cs61/blob/main/CS61_ERD_final_proj.mwb)**

**[Link to Database Build Plan](https://docs.google.com/document/d/1KPR8x_DBeQ9ceZjI3WD39Y_bEyNVy_VtZFfkqS-1o1I/edit?usp=sharing)**

# Milestone 3
[Link to script](https://github.com/sofiapjayaswal/cs61/blob/main/milestone3_script.sql)

## Task 1: Create schema of the database (DDL)

Screenshots:

<img width="220" alt="Screenshot 2023-08-14 at 9 38 55 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/ff601996-165e-4638-85c6-505b2d0cb2f7">. 

<img width="908" alt="Screenshot 2023-08-14 at 9 39 39 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/3af27ae6-dbc8-44b2-ba68-dad5e798dabd">

## Task 2: Import data into database


Our first step in constructing our database was downloading the csv from Kaggle, the online data site we used. Next, we cleaned up the dataset in excel. We filled in missing values (which were present in the total_bedrooms column) by taking the mean of the rest of the column as this was how the provider of the data on Kaggle recommends to do. From there, we uploaded the entire csv to mySQL using the command `LOAD DATA LOCAL INFILE <the path to the csv>`. We also had to set configurations correctly on mySQL using the `SET GLOBAL local_infile = 1;` command to allow access to local files. From there, we used queries with INSERT statements to insert columns from the table containing all of the table to smaller subtables. After all the data was distributed properly into the proper tables holding the correct attributes, we dropped the main table which had been holding the entire dataset.  

We had initially attempted to decompose the data into individual csv files prior to uploading them to mySQL, however we encountered errors in relation to foreign key creation and data population. Furthermore, we had initially set latitude and longitude as the primary keys for all the tables, but when we inserted the data from the csv file into mySQL, we received warnings that there were duplicate latitude and longitude pairs and therefore, they could not be used as a composite unique identifier. In response to this error we found, we added an auto incremented attribute called `block_id` which functions as the primary key in every table. Block_location is the parent table and the other tables reference block_id as a foreign key.

## Task 3: Execute SQL Queries

**Question:** What is the average population density (households per person) of blocks in California? Do more wealthy neighborhoods have a lower population density?

**Query:**

<img width="726" alt="Screenshot 2023-08-14 at 9 41 19 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/9914a9a1-bd6d-48e5-a87e-c8c33c1650eb">

**Results:**

<img width="311" alt="Screenshot 2023-08-14 at 9 41 31 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/38bc106b-6408-4d17-96cc-f4f8ba226fed">

These results do not indicate a clear correlation between population density (determined by households divided by population) and wealth in California blocks. As the population density increases, no clear trend can be observed in terms of the median income decreasing. That said, one can see at times that there is some correlation as seen in the first entry that the block with the smallest population density has a high median income.


# **Milestone 4**
## **Task 1: Database Features and Enhancements** 

### [Client Website](https://cs61-final-frontend.onrender.com/query)
One feature we implemented was a React client interface website where the user can examine visualizations as well as make their own queries and view results on an interactive map. Initially, we began implementing this on [this repo](https://github.com/sofiapjayaswal/cs61) using a Vite starterpack I (Sofia) had built in COSC052. However, after trying to complete some tutorials, we found ourselves running into issues related to the starter pack so we decided to create a new repository and use [create-react-app](https://create-react-app.dev/).

The first step we took was running our database on an EC2 instance so the database could be accessed remotely. We followed [this tutorial](https://towardsdatascience.com/running-mysql-databases-on-aws-ec2-a-tutorial-for-beginners-4301faa0c247) to do so. We then connected the instance to MySql Workbench so we could run the script we created in Milestone 3 to create our database. 
The next step in deploying this web application was connecting our MySQL database to the website, which took many attempts. At first, we looked into PHP, following this [tutorial](https://www.youtube.com/watch?v=PofrPbGcXV0). However, after completing the tutorial it did not connect properly to our database because of how we need to first SSH into the database EC2 instance and then connect to the database. So next wee attempted to follow [this tutorial](https://www.youtube.com/watch?v=lwOsI8LtVEQ). However, we ran into problems with Heroku and having to pay to host our database there. Finally, we came across [this guide](https://medium.com/@devontem/nodejs-express-using-ssh-to-access-mysql-remotely-60372832dd08) on how to create an SSH tunnel to then connect to mySQL. We had to update the code with the correct configurations for our EC2 instance and mySQL database. After reconfiguring the code many times and fixing bugs, we eventually were able to successfully connect our backend to the database.

Next, we implemented the interactive Google Map into the frontend using [@react-google-maps/api](https://www.npmjs.com/package/@react-google-maps/api). We followed these tutorials/references: https://medium.com/@morgannegagne/google-maps-with-react-951c12b723ad, https://dev.to/thomasledoux1/easy-way-to-integrate-google-maps-in-react-1j6j, and https://codesandbox.io/s/react-google-mapsapi-multiple-markers-infowindow-h6vlq?file=/src/Map.js. We ran into some issues with how to incorporate our API key correctly without exposing it to git but eventually found that a hidden .env file worked. 

After getting the map correctly loaded, we set up the connection between the frontend and backend by using axios in the frontend and creating an Express router in the backend. Axios would make a GET request to the route set up in the backend, requesting information. We first set this up without implementing the filters to get it working. At first, we set it up so as soon as the user pressed on the explore page, a GET request for all latitudes and longitudes was made to the backend and then all (latitude, longitude) pairs are sent back to create a marker for each pair on the map. Since, there were so many data points in our database, we decided to implement lazy loading so only the closest 1000 pairs were rendered as markers on the map.

Then we implemented modals that appear when markers are clicked to show information sent from the database using [react-modal](https://www.npmjs.com/package/react-modal). Lastly, we implemented filter dropdowns following [this tutorial](https://blog.logrocket.com/customize-reusable-react-dropdown-menu-component/). The filters were then sent as parameters in the GET request URL to the backend and the queries made to the database were based on the parameters.

### Analysis and Visualization of Dataset 

#### Graph #1 Process

To analyze our database, we knew we wanted to create graphs and correlation charts to visualize relationships. Specifically, we decided to examine housing prices, house age, and ocean proximity. The first query we chose to plot was from `Milestone 1`:

> In comparing the age of houses and total rooms, what relationship can we draw between the decade houses are built versus the size of the building?

To do this, we chose to use a Google Colab notebook with Python code structure. Typically, we intended to use VS Code for this section, however were faced with difficulty when trying to grab the data from the GitHub page. The code for this graph is linked [here](https://colab.research.google.com/drive/12JzOhJDIA2z4OqKoCXC_UrYxwxjRjwsj?usp=sharing) (references an earlier GitHub page from the project). Following various tutorials, we decided to utilize several libraries to construct our graphs. The first was `os`, which allowed us to access the dataset via the GitHub page.

```python
if not os.path.exists("cs61"):
    !git clone https://github.com/sofiapjayaswal/cs61.git 
```

 At first, we attempted to grab the data from the path on our computers, however ran into loading issues due to the size of our data. Next, we used the `pandas` library to read the data from the csv. 

```python
data_read = p.read_csv("cs61/dataset_61.csv")
```

Next, we had to figure out how to get the decade from the `housing_median_age` column. This column holds how many years ago the houses on the block were built, on average. Thus, we deducted that if the house was 40 years old we could take the (housing_median_age // 10) * 10 to group these houses together by decade. For each group (decade), the code then calculates the average number of `total rooms` and the average number of `total bedrooms`. In our dataset, `total_rooms` refers to the total number of rooms (excluding bedrooms) in all houses in the blocks, and 
`total_bedrooms` refers to the total number of bedrooms in all houses in the block. This was a challenging point in the code as we were initially unsure how to take the average of just a specific decade rather than all of the data. Next, we mapped the decade to the age. For instance, if a house was 40 years old, it was mapped to be in the 1980s. Next, we moved on to the actual plotting and visualization. For this, we imported the pyplot module from the matplotlib library (following documentation found [here](https://matplotlib.org/stable/tutorials/introductory/pyplot.html)) to create the graphs. We plotted the rooms on the block on the y-axis and the decade on the x-axis. 

<img width="887" alt="Screenshot 2023-08-25 at 11 47 36 AM" src="https://github.com/sofiapjayaswal/cs61/assets/113393291/8d23ac22-3c13-41eb-b83c-60e1e8604bbc">


**Graph Analysis**

There is a clear relationship present from the graph: as time progresses, more rooms arise on the block. Both total rooms and total bedrooms show this relationship (visible by the upward motion of the lines). This correlation makes sense when you look at the population of California from 1970-current (see graph below from this [source](https://www.macrotrends.net/states/california/population)). It makes sense that as the population increases, more housing needs to be provided to accommodate the influx of people. As more housing is generated, more rooms are constructed. 

<img width="976" alt="Screenshot 2023-08-25 at 10 57 15 AM" src="https://github.com/sofiapjayaswal/cs61/assets/113393291/5fd476e6-8245-4ce2-b898-cde5a0a4715f">

#### Graph #2 Process

Next, we decided to look at how ocean proximity affects housing prices: 

> What is the correlation between house value and ocean proximity?

We followed the same process described in the first graph to access the dataset. We then took the median of each option in the `median_housing_value` column (<1hr ocean, inland, island, near bay, near ocean). We then plotted the median house value on the y-axis and the ocean proximity on the x-axis. We chose to utilize a bar chart for easy visualization. The code for this graph is linked [here](https://colab.research.google.com/drive/12JzOhJDIA2z4OqKoCXC_UrYxwxjRjwsj?usp=sharing).

<img width="915" alt="Screenshot 2023-08-25 at 11 46 49 AM" src="https://github.com/sofiapjayaswal/cs61/assets/113393291/4b5849e5-aa78-40a6-a2ef-9d4beaca8dbe">


**Graph Analysis**

We were relatively surprised by the results of the graph. Our initial thought would be that the `near ocean` section would be the most expensive, however the `island` section was. This makes sense, however, when you factor in islands such as Catalina Island which is notorious for its expensive real estate. The `inland` section was the least expensive, which followed our predictions. 

#### Map Visualization Process

During our research of various libraries to improve our visualizations, we found one called folium. [Folium](https://python-visualization.github.io/folium/modules.html) allows users to make interactive maps from their datasets. There were several other map visualization tools we attempted to use but Folium proved to be the most intuitive and have the most documentation. We access our data in the same way we did in the previous graph creation. We first used the `folium.Map()` function to create the map. 

```python
california_map = folium.Map(location=[36.7783, -119.4179], zoom_start=6)
```

This function took the approximate center of California (as coordinates), and the zoom setting which fit the state onto the screen. An issue we ran into was the size of our data. We were getting overflow errors when we tried to use the entire dataset, so we modulated down to 9,000 entries. This still provides an interesting and robust visualization of the data. We next looked specifically at the `median_housing_price` column, and set the color of the points depending on how expensive the houses were. We next used the `folium.CircleMarker()` function to plot the points. The code for this map is linked [here](https://colab.research.google.com/drive/12JzOhJDIA2z4OqKoCXC_UrYxwxjRjwsj?usp=sharing).

Our map displays the `median_house_value` (median of the household prices of all the houses in the block). The colors indicate which price sector the block falls into. Houses under $100,000 are colored green, houses between $100,000 to $500,000 are colored purple, houses between $500,000 and $1,000,000 are red, and houses over $1,000,000 are colored blue. The code for the colors is shown here:

```python
for _, row in data.iterrows():
    if row['median_house_value'] < 100000:
        color = 'green'
    elif row['median_house_value'] > 100000 and row['median_house_value'] < 500000:
        color = 'purple'
    elif row['median_house_value'] > 500000 and row['median_house_value'] < 1000000:
        color = 'red'
    else:
        color = 'blue'
```

<img width="951" alt="Screenshot 2023-08-25 at 11 45 00 AM" src="https://github.com/sofiapjayaswal/cs61/assets/113393291/53530506-f631-4132-ac05-354625ce6f65">

**Map Analysis**

The map provided an interesting complement to our graphical results from Graph #2. Many of the more inland housing blocks are colored purple (<100,000 in median value), which supported our graphical results. Homes in Newport Beach and Beverly Hills predominantly fall within the higher-priced brackets, reflecting the premium real estate trends associated with these locations.

<img width="558" alt="Screenshot 2023-08-25 at 11 45 59 AM" src="https://github.com/sofiapjayaswal/cs61/assets/113393291/2147e284-d058-49ea-ae2d-f3be8f31619c">

## Task 2: Queries 

**Query #1:**


<img width="697" alt="Screenshot 2023-08-27 at 9 37 45 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/7ede1276-8af7-4cf7-b93e-ae2ce68d52e2">



**Results:**


This query examines population density. To find the population density of blocks in California, we did households divided by population. We then joined the financial info table with the block size table to have access to median income information. As is displayed in the graph below, there is no clear correlation between population density and median income. 

<img width="380" alt="Screenshot 2023-08-27 at 9 38 04 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/3a22f7a3-210a-4bd6-8649-552920cd81ce">

<img width="1148" alt="Screenshot 2023-08-27 at 10 20 29 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/a3c4a143-16f3-4e03-aaf8-cfb58cf1827f">



**Query #2:**


<img width="899" alt="Screenshot 2023-08-27 at 9 48 11 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/dd840528-a961-4c22-b82f-e7c6de67356b">


**Results:**


This query correlates directly with the visualization we conducted for Graph #1 from the prior section. 


<img width="386" alt="Screenshot 2023-08-27 at 9 48 38 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/67e02467-b0a3-427b-8b42-3984f2b02576">


**Query #3:**


<img width="777" alt="Screenshot 2023-08-27 at 9 55 50 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/3d2b4131-d99b-4cac-9f6c-a1919df537a8">


**Results:**

The graph below displays the relationship between the average number of rooms per household and median income. As is displayed by the graph, there is no clear relationship between the two. Our initial prediction was that a higher median income would correlate with more rooms per household, but this was not clearly shown by the graphical results. 


<img width="625" alt="Screenshot 2023-08-27 at 9 56 52 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/03f2b737-edcd-4ac6-a2b3-2b039bf2157f">
<img width="800" alt="Screenshot 2023-08-28 at 11 41 47 AM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/964f7d71-830a-4e45-9a82-09797e7bfd82">





**Query #4:**

<img width="859" alt="Screenshot 2023-08-27 at 10 06 03 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/2a02645f-aac3-45bb-9538-8db35409313a">



**Results:**


This query correlates directly with our Graph #2. The output shows the ocean proximity categories, in order from most expensive (Island) to least expensive (Inland). 

<img width="325" alt="Screenshot 2023-08-27 at 10 06 14 PM" src="https://github.com/sofiapjayaswal/cs61_final/assets/113393291/d45933ca-8c6c-43d9-9e01-9bf3523cab3a">

# References 

[Folium documentation](https://python-visualization.github.io/folium/)

[MatPlotLib documentation](https://matplotlib.org/3.1.1/api/_as_gen/matplotlib.pyplot.html) 

[Pandas Library Documentation ](https://pandas.pydata.org/docs/)

[Understanding how to read a CSV from GitHub ](https://www.skytowner.com/explore/reading_data_from_github_in_pandas)

[Seaborn Library Documentation ](https://seaborn.pydata.org)

[Understanding how to group data in Pandas library ](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)

[Understanding how to use SSH to access MySQL](https://medium.com/@devontem/nodejs-express-using-ssh-to-access-mysql-remotely-60372832dd08)

[Using @react-google-maps/api](https://codesandbox.io/s/react-google-mapsapi-multiple-markers-infowindow-h6vlq?file=/src/Map.js)

[Using Google Maps with React ](https://medium.com/@morgannegagne/google-maps-with-react-951c12b723ad)  

[Using Google Maps with React (more info) ](https://dev.to/thomasledoux1/easy-way-to-integrate-google-maps-in-react-1j6j)

[React-modal information ](https://www.npmjs.com/package/react-modal)

[Deploying A React, Express, MySQL Website Tutorial](https://www.youtube.com/watch?v=lwOsI8LtVEQ)

[Running MySQL Databases on AWS EC2 — A Tutorial for Beginners](https://towardsdatascience.com/running-mysql-databases-on-aws-ec2-a-tutorial-for-beginners-4301faa0c247)

[PHP Google Maps MySql Tutorial](https://www.youtube.com/watch?v=PofrPbGcXV0)










