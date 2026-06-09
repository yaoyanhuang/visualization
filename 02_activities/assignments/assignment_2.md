# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
       I like      
       https://public.tableau.com/app/profile/tedy.iskandar/viz/FishingSpotinIndonesia/Dashboard
       Fishing Spots In Indonesia by Tedy Iskander is an interactive infographic that consists of several pieces of data. It includes a bubble map of Indonesia of the apparent fishing hours and uses color to highlight where the most fishing population resides. Text labels also provide information about the islands of Indonesia. The intended audience is likely the general public rather than a specialized audience, adults, and people who may be interesting in geography or trade. 

       The choice of an infographic here is useful because it is able to effectively combine information from graphs, images, and text. The text is not too small to read and not too wordy. The placement of text also has a good flow and hierarchy, using larger font size and different font for titles, subtitles, and bolding province names to make them stand out. It also helps stand out, as Midway (2020) writes “infographics were found to have the highest memorability score and that diagrams outperformed points, bars, lines, and tables in terms of memorability.” However, to improve, I would make the sentence “41% of national fishing population” in a box or differentiated by font from the bottom text “East Java…are top 6 provinces that have the largest fishing population.”

       The infographic follows all 4 principles outlined by Kennedy et al. (2016) for perceived objectivity and factual basis. It has a clean 2-D images for both the map and bubble plot layered on top and includes the data source at the bottom of the image. Not only do they cite the source, but they also cite the date the data is collected.

       The use of a bubble map to convey information was also a good choice to convey numerical data with spatial data. It provides high data-to-ink ratio. The use of a white border around the bubbles was also a good way to provide visual clarity when the bubbles overlap. A description about how to read the bubble map was also effective for the audience.

       The colors are also well chosen. A blue-green for the bubbles indicated fishing locations and apparent hours, which has an association with the ocean. Provinces with high fishing population are a choropleth map in purple, which provides a good contrast to the green. Population in a different data form also helps to create a distinction between the two data sources presented as the use of a bubble map in a different color on the provinces may create an association according to gestalt principles. Things I would change would be to make it more clear what “Most fishing population means” in the color legend and change yellow for “other” fishing vessels to another color that is more visible on a screen. A scheme that is color blind friendly can also be chosen.
       ```
       ```
       I Dislike
       https://public.tableau.com/app/profile/constantin.dumitriu/viz/CustomerBehavioralAnalyticsSegmentation/Dashboard1
       This interactive dashboard looks at customer purchases analytics to map income vs spending behaviour amongst groups. The intended audience might be a marketing director looking at their customer behavior or a report to other executives in a company looking to understand their customer base’s spending and income. The visualization is meant to explore the data and used as an analytical tool to identify trends rather than convey a message or narrative. Taking this view, it fails on many accounts.
       Of the 4 conventions of data visualization outlined by Kennedy et al. (2016) for factual bias, it fails to include a data source anywhere. It is not at the bottom of the image or in the description, which makes the data seem less trustworthy. Of course, this dashboard is likely intended for the user to copy and upload the data themselves. However, if that is the case, then there could be a note about that. 

       Some visualization choices are also confusing and increase the audience’s cognitive load. While the shapes are clean, the lack of y-axis for all 5 graphs makes it difficult to read the figures. For example, in the lollipop figure titled “The most engaged age groups by measuring spending behaviour”, the x-axis can intuitively be read as age brackets, but the y-axis is missing. All we have is a number label. It is not until you hover over the bar that it reads “spending efficiency”; it is also unclear how this factor was obtained or calculated. The graph “Correlation of spending behavior and annual income across customer segments” has a similar problem with “spending score” as a y-axis that is not visible until a user highlights it. I would update all figures to have y-axis as well as a note below the figure on how parameters are calculated, e.g. spending efficiency = income / spending.

       The classification of customer segments into “impulsive”, “platinum”, “potential”, and “standard” is also unclear how this was decided. The color choices going from a purple to red continuum also implies the data is representing two extremes rather than qualitative groups. As Midway (2020) writes, “Color represents information, whether in a direct or obvious way, or in a direct and subtle way.” A qualitative color scheme where the intensity is not altered is a better way to group this, e.g. colors red, green, blue, orange.

       Finally, the interactive dashboard aspect is also unclear due to the lack of labelling. When clicking on individual data points under the graph “Correlation of spending behavior and annual income across customer segments”, all the other graphs alter. The idea that the data is for each of the 4 customer segments is unclear when the user interacts with individual groups instead of colors. Instead, only the legend at the bottom should be interactive for the user to clear this.

       Additional References
       Midway, S. R. Principles of Effective Data Visualization. Patterns 2020, 1 (9), 100141. https://doi.org/10.1016/j.patter.2020.100141.
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [x] Create a branch called `assignment-2`.
- [x] Ensure that the repository is public.
- [x] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [x] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
