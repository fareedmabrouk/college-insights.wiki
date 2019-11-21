# **College Insights**
###### Codename: College Major Guide
#### The Team: Xinyu Cao, Fareed Mabrouk, Skye Tian, Quinn Wang
#### Affiliation:
Info-201: Technical Foundations of Informatics The Information School

University of Washington

Autumn 2019
### **1.0 Introduction**
#### 1.1 *Problem Situation*
Our problem space might affect students looking to attend college, as well as the colleges who will be receiving these students. The ethical implications of our model can include a negative feedback loop of university rankings as described by O’Neil, and drive students away from colleges that don’t have the raw statistics to place it high on the rankings despite having other redeeming qualities. As a group, we understand the difficulties that came with deciding a major, and realize that there are a multitude of factors that could influence this decision. This is why we aim to simplify these factors in an understandable format that easily lets students compare these factors between colleges.
#### 1.2 *What is the problem?*
Incoming freshmen into higher education are uninformed on the benefits and drawbacks of certain majors, and in order to make an informed decision on what they wish to pursue, we believe they should have the facts. This may include student completion rates, satisfaction of higher education by location, and debt/earnings post-degree. A lack of insight into the future of major competitiveness and availability is also an issue that needs to be addressed, so our group aims to students who have difficulties deciding their majors.
#### 1.3 *Why does it matter?*
It matters because colleges usually have hundreds of majors available for students. It is really hard for college students and their parents to decide what they want to major in while considering future situations of the major. If a student chooses to major in a field he interests in but ignores the fact that it has a low employment rate, it is not an ideal major for him. Moreover, if the student is forced to choose a major just because the salary afterward is high, college life could be painful for the student. In sum, our project will provide the most up-to-date and helpful information for college students to search for their ideal major.
#### 1.4 *How will it be addressed?*
This project collects data from various resources and integrates them into an overall outlook, presenting an inclusive trend of the current most popular majors in bachelor’s degrees (ranking by popularity). It provides a key indicator and guideline for incoming college freshmen to choose a college major based on the major’s prospects, including employment rate of majors and annual salary of alumni graduated from specific majors, across different states and period. Ultimately, the project will offer a clear direction for incoming freshmen on which way they should go further.
### **2.0 Research Questions**
1. What top ten majors are the most in-demand for the current job market across the United States.
2. How are those top ten majors related to the average salary and employment rate
3. From a salary standpoint, graduates from which school can expect the greatest increase in salary development?
5. What are the most popular majors in each state?
### **3.0 The Data Sets**
1. The name of the first data set is “Salary increase by major” and contains 8 attributes as well as 59 observations. The dataset was obtained from the Wall Street Journal, it lists 59 undergraduate majors and starting median salaries, mid-career median salary, Percent change from Starting to Mid-Career Salary, and Mid-Career 10 to 90th Percentile Salary for each major. Link: [Salary Increase by Major Dataset](https://www.kaggle.com/wsj/college-salaries/version/1#degrees-that-pay-back.csv)
2. The name of the second data set is “Bachelor's degrees conferred by postsecondary institutions, by field of study and state or jurisdiction: 2015-16” and contains 12 attributes as well as 50 observations. The dataset was obtained from the national center for education statistics, it contains ten main categories of college majors in the U.S. and how many students are in each of the ten majors for 50 states. By looking at this dataset, we can filter out the most popular category of major in each state. Link: [Bachelor's Degrees Conferred by Postsecondary Institutions Dataset](https://nces.ed.gov/programs/digest/d17/tables/dt17_319.30.asp)

Data wrangling: The datasets we have used are not perfect. They contained NA values and many values are in the character form rather than the numeric form. In order to fix them, our group members learned to use “as.numeric” to change the values from character type in numeric and used “str_replace_all” to replace the dollar signs in the datasets. Moreover, to make our datasets easier to use, we have joined different datasets together to make a “perfect” one and used “na.rm  = TRUE” to deal with the missing values. 

Strengths and weaknesses of the datasets: The direct stakeholders for our project would be all university students who have problems with choosing a major. For the datasets we chose, the median salaries are calculated based on 269 universities/colleges in the United States. Though our datasets do not include all universities in the U.S., I think universities/colleges in the datasets are relatively representative of our direct stakeholders. Also, there are both starting salaries and mid-career salaries included in the datasets we use, so from the perspective of our direct stakeholders, it would be good to see the development of majors they are going to choose. However, our datasets did not show many factors that our indirect stakeholders care about, so our indirect stakeholders might receive less information than our direct stakeholders.


### **4.0 Information Visualizations**
![Location quotient of petroleum engineers by state](https://www.bls.gov/oes/2017/may/sl172171.png)
1. A map with our “most popular majors though states” might be a good option for us to visualize, like the graph above. In this graph, the top 3 popular major categories though states would be presented. The shade of color on the map should be based on the salaries or employment rate in different states.(Source: United States Department of Labor)

![Histogram of median annual earnings by subject](https://www.ifs.org.uk/uploads/2_98786154_uni_earnings_640_v2-nc.png)

2. A histogram can help us display salaries among different majors. There would be two variables, majors and the amount of salaries. This way of visualization helps us to compare the difference of salary among majors. (Source: BBC News)

### **5.0 Technical Description of Shiny Application**
Our data was sourced in through a CSV file, so there was no need for API calls. To construct our Shiny application, we used the shiny, readr, dplyr, and ggplot2 libraries, however this may change as we continue to add to our site. Our main file structure includes an app.R file in the root directory, a www folder that includes our images that will be hosted on the about me page, and then a data folder where we store our CSV files. The overarching question we hope to answer is that of uncertainty from incoming college freshman of how certain majors they’re considering stack up, as our data visualizations should provide the user with an objective comparison of their majors in different categories.

### **6.0 Conclusion** 
* #### The Strengths and Weaknesses of the Project 
Our project is designed to help college students to find their most-desired major by giving them salary information and top majors in each state from various credible datasets. Moreover, our project has included visualization part, which will make the results more understandable to the viewers. However, our project is not perfect since the project has not been fully finished at this point. For now, we have only included one visualization in our shiny application, which is not enough to show all  data viewers want to know. In addition, the layout of our shiny application will also be improved to give a nice and clear impression for the viewers.
* #### Main Lessons we have Learned
From this project, we have learned how to integrate and interpret the datasets as well as how to build a minimum functioned shiny application using R. The project also gives us an opportunity to further work with dplyr, shiny, ggplot2, plotly and so on. Most importantly, our group members worked hard together to find valid datasets and figure out meaningful research questions that made up the solid foundation for this project.
* #### Future work we might pursue
For the final deliverable, we will finish our visualization parts to better answer our three questions, including box plots based on different majors selected by our users, an interactive map which would show top majors which has higher salaries, bar graphs which compare salaries in different types of school, etc. Also, we would make our interactive parts more user-friendly, by changing colors and units. For the page architecture, we may change the shape of some buttons to provide a more clear pages for our users.

### References
Britton, Dr Jack. “The Degrees That Make You Rich... and the Ones That Don't.” BBC News, BBC, 17 Nov. 2017, https://www.bbc.com/news/education-41693230.

“Digest of Education Statistics, 2017.” National Center for Education Statistics (NCES) Home Page, a Part of the U.S. Department of Education, https://nces.ed.gov/programs/digest/d17/tables/dt17_319.30.asp.

Journal, The Wall Street. “Where It Pays to Attend College.” Kaggle, 29 Apr. 2017, https://www.kaggle.com/wsj/college-salaries/version/1#degrees-that-pay-back.csv.

Yu, Shi, et al. “Self-Determined Motivation to Choose College Majors, Its Antecedents, and Outcomes: A Cross-Cultural Investigation.” Journal of Vocational Behavior, vol. 108, 2018, pp. 132–150.

O'Neil, Cathy. Weapons of Math Destruction : How Big Data Increases Inequality and Threatens Democracy. First ed., Crown, 2016.
“17-2171 Petroleum Engineers.” U.S. Bureau of Labor Statistics, U.S. Bureau of Labor Statistics, 30 Mar. 2018, https://www.bls.gov/oes/2017/may/oes172171.htm.

### Appendix 1: Data Dictionary
![](https://i.imgur.com/KfHEkV2.png)
![](https://i.imgur.com/wl6jR19.png)

### Appendix 2: Reflections
#### Xinyu Cao:
From this project, I have learned how to integrate different datasets and combined them into one. Moreover, I have spent a lot of time figuring out how to convert the columns from character into numeric, which I have never done before. This project makes me realize that many datasets we can find online are not all ready for us to use, we have to convert them if we want to use them. However, it can be frustrating when I cannot merge the datasets and they kept showing me NA values instead of the numbers I want. In other words, it can be frustrated when things didn’t work as the way I wanted to be, but I’m glad that I had enough patience to work it all through. As I worked through this project, I wrote code based on the data I had and getting the results without my personal bias. In addition, I kept challenged myself as I found there are so many things I can do with R. I believe in the future, I will be willing to explore the data and learn more about R.
#### Skye Tian:
Choosing a major in college is a tough thing for me, especially when I was a freshman. There are so many majors in universities and so many things I’m interested in,  so making a decision on a major could be difficult. My teammates have the same confusion when they entered college. That’s the reason why we chose this topic. In this project, we try to provide some measurable factors,  salaries,  to those students who meet problem on deciding the major. Dealing with data by R can be challenging for me. Though I’ve already done some assignments, the csv file found on the website may need more wrangling to make it usable for us. The dataset we found was filled with characters rather than numeric, though it looks like all numbers. I have to delete dollar signs, dots and commas in each row, then I can do the summarizing on the dataset. Just looking at the solution seems easy, but for the person who uses R for the first time, I tried many different methods to get the correct result. Learning new things is exciting for me. Talking to the computer to analyze data might be harder than calculating by ourselves, but I really enjoy the efficiency and creativity of computer programs once we finished the code. 
#### Quinn Wang:
Thus far, I learned a lot from doing this project with my teammates. Basically, the project is designed for helping incoming college students choose a major by presenting various data information such as salaries associated with specific majors and the most popular majors in different states. By doing this project, I definitely improved my coding skills such as the shiny application as well as dplyr coding. In addition, more importantly, I learned the ability to solve problems. Since a relatively complex visualization for the user to interact with is required for this project, I did encounter several coding challenges which make me pretty frustrated. However, it is also the reason why I was so attracted by this kind of problem solving process. When the code did run successfully and the visualization I designed jumped in front of my eyes, it is worth every second I spent on it. 
#### Fareed Mabrouk
My journey of creating a functional website with interactive visualizations did not come without its challenges. Laying the framework for the Shiny application was not possible without a solid understanding of the basic layout of the site which meant a high level of collaboration within our team was necessary. Coordinating a complicated project with several group members definitely solidified my skills in teamwork and exploring unfamiliar technologies solidified my skills as a programmer. While figuring out the Shiny syntax to allow for a functional interface proved frustrating, the best moment was seeing all the parts come together in our working visualization. The idea of creating full website with multi-page functionality that responds to user input, as well as knowing that all of it was created from scratch in a short amount of time was personally a very satisfying feeling. If we were to restart with the knowledge we have already gained, I think distributing out smaller sub-tasks versus trying to tackle a very large problem at once would have been more effective. Despite this, I’m still proud of what we have put together so far and I think it will make for an attractive Shiny application when we eventually submit our final version. 
### Appendix 3: Use of Envisioning Cards
* #### Direct Stakeholders 
For our project, the direct stakeholders can be all university students who meet problem with choosing a major. Our project would provide a measurable factor of choosing a major, salaries, to help our director stakeholders make decisions.
* #### Indirect stakeholders
Parents can be indirect stakeholders for our project. Students’ majors are usually related to student loan and future jobs which parents may care about.
* #### Stage of Life 
For users who are in different ages might have different conclusions viewing the same data. For our project, it might be more related to the university class standing, which presents the different ages in universities. Our project project provides salaries as a factor which may influence deciding majors. This factor, salaries perhaps weight different in different class standing. For example, freshmen may focus on their interests, but the seniors are more sensitive to the starting salaries to repay their loans.
* #### Remembering and Forgetting
This term means what is more highlighted and what is obscured in the system. In our project, the salaries are highlighted for different majors and colleges. However, there might be more factors influence choosing majors, such as, interest, parents’ wishes, etc. We would focus on the relationship between majors, colleges, regions and salaries in our project.
