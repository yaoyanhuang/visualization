Dataset link:https://data.ontario.ca/dataset/greenhouse-gas-emissions-reporting-by-facility

    > What software did you use to create your data visualization?
    Python

    > Who is your intended audience? 
    The intended audience is someone who has an interest in GHG tracking such as a scientist, policy or admin, advocate. They are expected to have some knowledge of what greenhouse gases are and typical sources. The graph was made in mind for scientific journal publication or a government report. The emissions are grouped in a way typically done in GHG reporting such as by the EPA. For example, all other gases with fluorine atoms were grouped under Fluorinated gases or F-gases as is convention. 
    
    > What information or message are you trying to convey with your visualization? 
    A high level overview of trends in greenhouse gase emissions (GHG) over time. This visualization is meant to easily distinguish if emissions are going up or down and the main chemical drivers of CO2e emissions. For example, we can see that since 2018, total CO2e has starting increasing again, and that methane and nitrous oxide, fluorinated gases appear to be the main drivers.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    The concept of making the visualization perceptual was considered by instead of overlaying the plots, 6 subplots were created due to the variation in the y-axis scale and to decrease the cognitive load. All data points were kept in the same as a circle with the same plot size and the only difference was the color for each GHG. 
    
    To ensure the visualization is substantive, the data source is reported at the bottom and clear axis labels, units, and titles were used so readers understand the data being reported and trust the source.

    Aesthetic considerations were made when choosing colors, including ensuring all gases are a different hue for categorical data, and altering the saturation so that they are not too bright to look at. 

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    The python code takes in a csv file and applies all the data analysis. So if new data comes out, this code can be run to replot with the additional years. Some axis values may need to be adjusted to ensure everything fits as it is currently manually set. 
    
    The figure code will also ensure that the same visualization will be produced each time. Python being open access can ensure this visualiation is reproducible. The code also saves it to a local directory.

    > How did you ensure that your data visualization is accessible?  
    The intended format is a print journal or report so I ensured font sizes are at least 12 pt. The default sans-serif font from python was used which is easier to read for those with cognitive disabilities. The same font is used throughout, using bold, italics, font size to differentiate different heading levels instead of different fonts. I also ensured that the colors chosen are color blind accessible using the Paul Tol palette. A lower saturation was used for those who may have sensory issues.

    > Who are the individuals and communities who might be impacted by your visualization?  
    Scientists, politicians and those working in the Ministry of Ontario and in these facilities, and general people in Ontario who may be concerned about GHG emissions and climate change.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I decided to group certain gases together as "Fluorinated gases" because the values were low and potting each individually would increase the cognitive load. A simple sum by year grouping also fit my intended message instead of plotting each source individually.

    > What ‘underwater labour’ contributed to your final data visualization product?
    People who designed the colorblind pallette, people who collected the data (workers, volunteers at the ministry) and potential cargivers of the workers. Contributors to the python packages used and hosting to make it free. Those who advocated for data collection (if this was collected because of legislation) or due to net zero climate goals.