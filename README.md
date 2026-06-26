# Power Bi Jobs Dashboard 2

![main dashboard](/images/main_dashboard.gif)

## Introduction
This dashboard/Project is a continuation of the previously done jobs dashboard following **Luke Barousse's Youtube Course for Power Bi**. In this dashboard I explore more advanced techniques in Power Bi compared to the previous project.

[View the Previous Dashboard here](https://github.com/keithnyathi/Power_Bi_Jobs_Dashboard)

## Skills Acquired from the project

- ⚙️ **ETL**: Utilized Power Query to extract the data from the csv,  transforming the column data types(dates, monetary data into currency), creating dimensional tables as well as calculated columns and measures.
- 🧮 **Explicit Measures**: Through the use of Power Bi's engine, I created several explicit measures such as `Job Count, Job Percent, Median Yearly Salary, Median Hourly Salary, Median Yearly Salary(US), Skill Count, Skill Per Job`,  making it more convenient to then create visualizations and draw insights from them.
- 📊 **Core Charts**: For this dashboard, I mainly stuck to the `Clustered Bar chart, Line charts, Pie charts, Donut charts` as my main methods of communicating my data's story.
- 🔢 **DAX language**: I utilized DAX in coming up with explicit measures that are used in this dashboard
- 🎨 **Dashboard Design**: For this second iteration of the jobs dashboard, i opted to use a dark theme so that the elements of my dashboard standout visually.
- 🖱️ **Interactive Reporting**: 
    - **Slicers**: To dynamically filter the report by `Job Title and Country`
    - **Parameters**: These created a much more convenient way to visualize `Top Skills by Job Count , Top Skills by Job Percent , Top Job Title by Median Yearly/Hourly Salary` all in one page.
    - **Drill Through**: Allows users to navigate from the main dashboard summary to more detailed pages for either Job Title or Skill type.

## Dashboard Overview

### Page 1: Main Dashboard
![Main_dahsboard_parameters](/images/parameters.gif)  
*This section of the dashboard features the main summarized high level market view of the data story, it allows for a quick understanding and overview of the data through usage of slicers, KPI cards, main graphs and Parameters for `Median Yearly Salary, Median Hourly Salary, Job Count, Job Percent`*

### Page 1: Using DAX

![job_count_dax_measure](/images/DAX_job_count.png)  
*The image above shows one of the measures (Job Count) that i created using DAX , which i then used in the visualizations on my dashboard.*  


  

![median_yearly_salary_dax_measure](/images/DAX_median_yearly_salary.png)  
*The image above shows one of the measures (Median Yearly Salary) that i created using DAX , which i then used in the visualizations on my dashboard.*

### Page 2: Job Title Drill Through

![](/images/job_title_drill_through.png)  
*I created the above drill through pages so that they allow the user to dive in further into the data to get a more detailed look at the data via the job title category, one can see how each job title relates to metrics such as degree mention rate, health insurance coverage and remote work distribution.*

### Page 3: Skill Drill Through
![](/images/skill_drill_through.png)
*The last page of the dashboard showcases a detailed analysis of data related skills, how thier yearly and hourly salary flactuate throughtout the year.*


## Conclusion
Using Power Bi's advanced features such as DAX, explicit measures, parameters, Power Query, Drill throughs, buttons this time around allowed for this analysis and the creation of this dashboard to be much easier and intuitive.
