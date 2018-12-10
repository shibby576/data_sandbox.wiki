In order to improve my data analysis skills, I recently took the "[Intro to Data Analysis](https://www.udacity.com/course/intro-to-data-analysis--ud170)" course on Udacity. The focus of this course is to understand the data analysis process using Python and the following libraries: NumPy, Pandas, Matplotlib. With a basic background in python and separately in data analysis, this was a great intro into wrangling/modifying data, investigating relationships, and creating useful insights to share. My code from the coursework quizzes can be found in other notebooks([Lesson 1 code](https://github.com/shibby576/data_sandbox/blob/master/Udacity_Data_Analysis/Udacity_Data_Anlysis_Code.ipynb), [Lesson 2 code](https://github.com/shibby576/data_sandbox/blob/master/Udacity_Data_Analysis/Udacity_DA_Pandas_Numpy.ipynb)), they are a combination of my own code from quizzes and code copied from the lectures. To wrap up the course and solidify my learning, I did a basic data analysis project on the Titanic data set.

## Titanic data analysis

I chose the Titanic data set for this project because I was already familiar with it from previous projects and wanted to focus more on the technical concepts of implementing the analysis. I also like the Titanic data set because its easy to define a very clear objective function of predicting passenger survival. I generally followed the process of explore>wrangle>dive deep>draw insights and the following is a summary of what I learned about Python/Pandas for data analysis at each step. The Jupyter Notebook used for this analysis can be found [here](https://github.com/shibby576/data_sandbox/blob/master/Udacity_Data_Analysis/Titanic%20Analysis%20Project.ipynb).

### Import and Explore
I started by reading the CSV into a pandas dataframe and using the ".head()" and ".describe()" methods to get a sense of what the data looked like. Having already worked with the data set before, I had a sense what the data looked like, however I was really impressed with easy it was to get high-level information about the data. Also, although the Titanic data set is rather small, I was surprised to see how quickly it could be read into a dataframe and used. ![Screen-Shot-2018-12-10-at-9-59-40-AM](https://i.ibb.co/KwDfJ2b/Screen-Shot-2018-12-10-at-9-59-40-AM.png)

### Wrangle
From my past experience, I knew age would be a major factor in survival of passengers, but what I pandas made super easy to spot in the image above was that there were over 170 ages missing from the data set (by looking at the difference in count for PassengerID and Age). I decided this is the data point that I would test my wrangling skills out on. 

From prior experience, I knew gender was also a very important aspect of passenger survival, so I started by finding the mean age of men and women separately, with the intention of filling in the NaN ages for each gender with their respective mean. I successfully grouped the data by gender and retrieved the average of each, finding that the mean age of both genders was around 30. I personally had the most issues with this step of the process. Finding the mean's by gender was rather straightforward, however applying the ".fillna()" method for men and women challenged me. Without finding a working solution, I decided to just fill all Age "NaN"s, regardless of gender, the average age of all men and women. This wasnt optimal, but seemed reasonable. 
![Screen-Shot-2018-12-10-at-11-40-15-AM](https://i.ibb.co/JQjRFx5/Screen-Shot-2018-12-10-at-11-40-15-AM.png)

My biggest takeaway from data wrangling comes back to the ease of reading data into a dataframe. After making a number of mistakes updating values in the dataframe, i could easily just reread the data, updating the dataframe. Doing something similar in excel would be much bigger pain. 

### Dive Deep
With the data in a good place, I grouped the data into different subsets then applied the ".hist()", ".count", and ".size()" methods to dive a little deeper into how the data elements related to each other. Looking at a histogram of the ages of passengers, grouped by Survivors, you can see that the ages of survivors (in orange) are skewed towards the lower end. Also, its also clear here given the large blue spike that many of the age NaNs were in the group that did not survive. ![Screen-Shot-2018-12-10-at-11-28-38-AM](https://i.ibb.co/cXTdRGb/Screen-Shot-2018-12-10-at-11-28-38-AM.png)

Looking at the number of survivors grouped by gender also shows some interesting insight, suggesting that a much higher proportion of women survived that men.
![Screen-Shot-2018-12-10-at-11-31-19-AM](https://i.ibb.co/Xy4V69w/Screen-Shot-2018-12-10-at-11-31-19-AM.png)

Finally, I looked into the class in which each passenger was traveling in, with the hypothesis that higher classes tended to survive more. Grouping the data into survived and class then running the ".size()" method shows that at a glance, that higher proportions of upper classes survived. 
![Screen-Shot-2018-12-10-at-11-33-17-AM](https://i.ibb.co/jvt9xLn/Screen-Shot-2018-12-10-at-11-33-17-AM.png)

Class, Gender, and Age definitely seemed to be major factors in whether or not a passenger survived, but what was more important was the ease in which Pandas allowed me to do this analysis. In 8 lines of sloppy code I was able to get valuable insights into this data, which would have taken much longer with other tools. While this was a rather simple analysis, I really enjoyed seeing how the right tools can make data analysis easy. On to more learning!

