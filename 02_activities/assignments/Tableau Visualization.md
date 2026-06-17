Dataset link:https://data.ontario.ca/dataset/greenhouse-gas-emissions-reporting-by-facility
Link to Tableau Interface: https://public.tableau.com/app/profile/yao.yan.huang/viz/GHGEmissionsOntarioFacilities/Dashboard2?publish=yes 

    > What software did you use to create your data visualization?
    Tableau Public

    > Who is your intended audience? 
    The intended audience is someone looking to do analytics or report on GHG emissions, e.g. a ontario ministry worker or city worker for cities trying to achieve Net Zero policy.
    
    > What information or message are you trying to convey with your visualization? 
    Which cities contain facilities that are emitting the highest amount of GHG and of what type over time. The interface has year and Top N cities as filters to look at trends over time. This is intended as an analytics tool to see where emissions reductions may occur.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    The concept of making the visualization perceptual was considered ensuring all fonts were the same and the data always displayed by highest to lowest to decrease the cognitive load. Different colors were used to represent the different data for visual appeal. The data source is reported at the bottom and clear axis labels, units, and titles were used so readers understand the data being reported and trust the source. 

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    The dashboard currently uses a csv file as a data source. However, this could possibly be adapted with an API to automatically update the csv if new data is reported by the ministry. The original csv is not altered and any reported data and updates upon filtering are done by Tableau on the data source. Tableau Public is free but this type of visualization can also be done using Microsoft Power BI or a static version using python or excel pivot tables.

    > How did you ensure that your data visualization is accessible?  
    The intended format is an interactive dashboard on a screen. The filters are keyboard accessible although unfortunately the entire screen is not. It is also indended to automatically adapt to screen size so phones or tablets can also view.

    > Who are the individuals and communities who might be impacted by your visualization?  
    Analysts at the city or provincial level, scientists, politicians and general public of people in the cities of Ontario.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I decided to group certain gases together as "Fluorinated gases" because the values were low and potting each individually would increase the cognitive load. I wanted to include spatial data but a bubble was not possible due to lack of coordinates so a bar graph with city names was selected instead. I decided to add a Top N filter option with default 10 to ensure there is not too much clutter and users would not need to scroll. A select box over scrolling filter for year was chosen to ensure more user precision. 

    > What ‘underwater labour’ contributed to your final data visualization product?
    People who designed the colorblind pallette, people who collected the data (workers, volunteers at the ministry) and potential cargivers of the workers. Tableau company workers who design and maintain the public platform and software, people who built the cloud platform's data centre where this data is hosted.