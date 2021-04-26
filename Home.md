Welcome to the Nikhitha wiki!

process so that it is used in applications for business intelligence (BI), analytics and data visualisation. The data preparation components include preprocessing, profiling, cleaning, validation, and transformation of data; theThe process of data preparation is the data collection, combination, structuring and organisation y often include collecting data from various internal and external systems.

The task of data preparation is to blend, mould and clean data for analytical and other business purposes. The ins and outs of data preparation can be understanded through the five Ds: discovery, detention, distillation, documentation, and delivery.



Data preparation :

Prior to processing and analysis, data preparation is the process of purifying and transforming crude data. It is a major step before processing and includes often data reformatting, data correction and data enhancement combinations.

Data preparation for professional or commercial users is often a long undertaking, but it is crucial to contextualise information so that insights are transformed and bias resulting from poor data quality is eliminated.

Data needs preparation to involve these steps:

i) Unnecessary data deletion

ii) Fields of consolidation

iii) Data transformation

iv) Making data correction

v) Formats Change

Let us use an example with IoT devices that is similar to what was mentioned above to get a sense of how the data preparation works. Let's take an IoT monitoring device with 0 for the nominal function code and 1-5 error code based on a specific issue. Let us also assume that there are several generations of devices which send pings all over the world.

Generations of devices and regions are supplied with data sets. So for 3 generations, North America has three datasets and EMEA has 3 datasets for 3 generations of devices. And we are aware that, due to the inherent hardware, the oldest generation has a broadcast lag of 30 minutes. As a data scientist, you were tasked with building data visualisations to demonstrate how often error codes occurred and whether they are centralised in particular any region. But the data must be prepared with the following st before you load it into an analytical platform.


Data visualization is an interdisciplinary field dealing with data graphics. It is particularly efficient when the data are many, such as a time series.

These are the five criteria's to ensure excellence in the data visualization :

i) Show clearly the information

ii) In graph design, use simplicity

iii) Use a common alignment

iv) Maintain transparent visual encoding

v) Use standard working forms



As a series of steps Ben Fry develops Data Visualization as:

1) Acquire :
Obtain the data from a disc file or from a network source

2) Parse:
Give some structure to the significance of the data and arrange it into categories.

3) Filter:
Except remove the interested data.

4) Mine:
Use statistical or data mining methods to distinguish patterns or place data in maths.

5)Represent:
Select a fundamental visual model like bar diagram, list, or tree.

6)Refine:
Enhance the fundamental representation so that it is clearer and visually attractive.

7) Interact:
Add methods for data handling or control of visible features



Q6) We use randomize splitting techniques to split our dataset into training and testing where 80% of the data are randomly selected for training purpose and remaining 20% of the data are kept for validation purpose to examine model performance



Library (readxl)
read_excel("PublicHealthEnglandDataTableDistrict.xlsx")

xlsxFile <- system.file("extdata", "readTest.xlsx", package = "openxlsx")
df1 <- readWorkbook(xlsxFile = "PublicHealthEnglandDataTableDistrict.xlsx"), sheet = 1)

111)df1[c(1,3),]

IV) df1[c(1,2),]

V) data = df1[1:20,]


First we create a matrix of 100 randomly generated standard normal distribution and having 10 rows and 10 columns, then we have use hclust for hierarchy clustering using distance matrix and plot hierarchy chusters.


Agglomerative: This is a "bottom-up" approach: each observation starts in its own cluster, and pairs of clusters are merged as one moves up the hierarchy. Divisive: This is a "top-down" approach: all observations start in one cluster, and splits are performed recursively as one moves down the hierarchy.
