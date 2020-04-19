The dataset consists of 5 attributes:
* Province_State – Province/State within a country or region (some as null).
* Country_Region – Country/Region.
* Date – Date in the format of yyyy-mm-dd.
* ConfirmedCases – Integer value of confirmed cases at the date in the location of that row.
* Fatalities – Integer value of fatalities at the data in the location of that row.

As the encoding of the data goes, we have the Date attribute as a datetime object:

df_train['Date'] = pd.to_datetime(df_train.Date) 

Certain countries do not have any Provinces or States so for the null values of this attribute it is equated to “None”:

df_train = df_train.fillna({"Province_State": "None"}) 

The Country/Region and the Province/State attributes are both changed to category objects:

df_train["Country_Region"] = df_train["Country_Region"].astype('category')
 
df_train["Province_State"] = df_train["Province_State"].astype('category')

The model that we would use would be simple, an RNN.  RNN as the choice because we are predicting future data based on patterns.  The model as is would be extremely inaccurate because of the little data given in the initial dataset so data must be added.  Data we could add to the training dataset include density of the area, 1st or 3rd world , when the country goes on lockdown, hospital beds per capita, and type of government, etc.

Here is the current code:
![](https://github.com/aniljp97/DeepLearning/blob/master/Final%20Project/Increment%201/Screenshots/SC-1.png)

It currently print the info of the training dataset showing the types which have been changed for the initial objects. A sample of the dataset, specifically starting with the country of Algeria and printing the first 5 rows.
Here is the printing result of the code:
![](https://github.com/aniljp97/DeepLearning/blob/master/Final%20Project/Increment%201/Screenshots/SC-2.png)

[Video Run-Through](https://github.com/aniljp97/DeepLearning/blob/master/Final%20Project/Increment%201/Video/VID-1.mp4)

Contributors:

Anil Patel

Debbie Kirchner