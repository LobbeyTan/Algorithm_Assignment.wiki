# This is the Algorithm Design & Analysis [WIA2005] Group Assignment
To run the code you are required to install all the libraries

# Problem 1:
Python Library Applied: gmplot
API Applied: Google Distance Matrix API
New Sorting Algorithm Applied: Cocktail Sort

## Description:
In this problem, we are asked to plot the locations of all hubs, draw all the path for each customer to deliver the parcel from origin to destination, get the distance between origin and destination without going through the hub and also the distance going through the hub as well as suggest the courier company which has the least distance. 
First, to plot the locations of all hubs in the map, we used the gmplot python library to solve the problem. Gmplot is a matplotlib-like interface to render all the data we like on the top of Google Map. Several methods make creating an exploratory map view effortless. The output of gmplot is an HTML file, and we make 3 HTML files in which each file represents a customer. We used the marker() method to plot all the courier companies on the map, and it will display an info window containing the location and the coordinate of the companies when we click on the marker.
Second, to draw all the paths from origin to destination for each customer (including going through the hub and without going through a hub), we used the direction() method in gmplot. We also modify the code in gmplot to make the path have a different colour to separate the paths between the path without going through the hub(black), the shortest path going through the hub(red) and also all remaining paths(blue). We also add a layer parameter in the direction() method to overcome the problem when the path randomly overlaps other paths. We give the shortest path with the highest priority (highest layer).
Third, to get the distance between origin and destination without going through the hub and the distance going through the hub, we used the Google Distance Matrix API to solve this problem. This API requires the origin coordinate and the destination coordinate, and it will return a JSON file with all the info about the distance. We extract out only the distance between the origin and the destination. To calculate the distance for the path going through the hub, we need to get two distances, one from origin to the hub and another from the hub to the destination. Finally, we add the two distances up, and we will get the total distance from the origin to destination through the hub. 
Lastly, to suggest the courier company with the least distance, we need to sort the distance needed for all the courier companies. We used the cocktail sort to do the sorting. We sorted the companies in ascending order, and with this, we can get the company with the shortest distance ranked at the first of the list for each customer. 

## Elaboration on Cocktail Sort:
In this problem, the new algorithm we used is cocktail sort. We used cocktail sort to sort the courier company in ascending order with their distance to deliver the parcel of the customer from origin to destination through their hub. Cocktail Sort traverses through the companies in both directions alternatively. It will repeatedly swap the adjacent company if they are not in ascending order. As a result, we will get a list of companies in which the first company is the company that has the shortest total distance.


# Problem 2:
Python Library Applied: newspaper3k, nltk, plotly
API Applied: Google Custom Search API
String Matching Algorithm Applied: KMP algorithm

## Description: 
The news articles can be retrieved in three ways. The first is by selecting the URL of the news articles that are manually searched. Another way is we can search for articles on the spot using Google Custom Search API. The third way is by random scraping. There is a "Random Scraping" button in the GUI. When the button is pressed, the program will automatically search for articles. It will search 10 articles for each courier company. Since we are using multiprocessing, one processor is assigned for each courier company. The random scraping can also run simultaneously in the background while we are accessing other functions.  
The newspaper3k Python library is used to extract the content of the news articles directly. The news article is then being pre-processed, which is converting all words to lowercase, removing numbers and punctuations, and lastly being converted from string to a list of words. The nltk Python library is used to import the list of stop words. The list of words is compared with the list of stop words to remove stop words. The KMP algorithm is used to detect stop words. Then, the filtered list of words is converted into a dictionary of word-frequency pairs. A bar chart of word frequency is plotted using Plotly.
 
## Elaboration on KMP algorithm:
The KMP matching algorithm uses the degenerating property of the pattern. The basic idea of the KMP algorithm is that whenever a mismatch is detected after some matches, some of the characters in the text of the next window are already known. This information is used to avoid matching the characters that are known to be matched. The KMP algorithm is divided into two main steps, which are pre-processing and searching.

For pre-processing, the KMP algorithm pre-processes pat[] and constructs an auxiliary lps[] of the same pattern used to skip characters while matching. The LPS indicates the longest proper prefix, which is also a suffix. A proper prefix is a prefix with the whole string not allowed. LPS are searched in sub-patterns. Sub-strings of patterns that are either prefix or suffix are more focused. For each sub-pattern, the respective lps stores the length of the maximum matching proper prefix, which is also a suffix of the sub-pattern.

For searching, the value from lps[] is used to decide whether the following characters to be matched. The aim is not to match a character that is known to match. To use lps[] to decide the next positions, start comparing the pat[j] with j = 0 with the current text window characters. Keep matching characters txt[i] and pat[j] and keep incrementing i and j while pat[j] and txt[i] keep matching. When a mismatch is detected, we know that character's pat[0...j-1] match with txt[i-j…i-1]. We also know that lps[j-1] is the count of characters of pat[0…j-1] that are both proper prefixes and suffixes. From the above two points, we can conclude that these lps[j-1] characters do not need to be matched with txt[i-j…i-1] because these characters are known to be matched. 

## 
Problem Faced: Compare words in the web pages with the positive, negative, and neutral English words using a String-Matching algorithm  
New String-Matching Algorithm Applied: Z algorithm

## Elaboration on Z Algorithm:
Z algorithm is a linear time string matching algorithm that runs in O(n) complexity. It is used to find all occurrences of a pattern P in a string S, which is a standard string searching problem. Given a string S of length n, the Z Algorithm produces an array Z where Z[i] is the length of the longest substring starting from S[i] which is also a prefix of S. To apply the Z algorithm in string matching, the idea is to concatenate the string pattern and text and create a string "P$T" where P is a string pattern, $ is a unique character that should not be present in pattern and text, and T is text. It will build the Z array for concatenated strings. If the Z value at any point is equal to the pattern length in the Z array, then the pattern is present at that point.

We will apply this algorithm to compare the word that appears on the webpage with the positive, negative, and neutral English words. For example, the word "destroy" in the webpage will become the string pattern, P in the Z algorithm. Then, P will concatenate with each string of the positive and negative wordlist and perform the string-matching operation for each string inside the wordlist. Finally, it will construct the Z array and loop through it for matching conditions. If the pattern and length of the string in the Z array of positive wordlist match P, that string will be considered a positive word. Else if the pattern and the length of the string in the Z array of negative wordlist are matched with P, that string will be considered a negative word. Below will be the pseudocode of the generation of the Z array.


# Problem 3:
Problem Faced: Weightage for the sum of distance and sentiment analysis score.
New Sorting Algorithm Applied: Timsort

## Description:
In problem 3, we need to provide a conclusive result that combines distance and sentiment analysis and rank them from the best to the worst choice. The approach to the problem is to allocate weightage on the value of distance and sentiment analysis result, then sum up the total value. The total value would be the score of the courier company. In our program, we weighted our weightage more on sentiment analysis over distance. Since we understand that the company's reputation is more important, it assures customers that their parcels would reach the destination safely and efficiently. Besides, weighting more on sentiment analysis allows us to get better results of recommendation because the number of distances can be huge and influence the result and lead to bad recommendation because sentiment analysis becomes irrelevant. The total score of every courier company will be inserted into an array. We use Timsort to sort the courier company based on their total score. The highest score courier company is listed on first of the array, then goes the following.
 
## Elaboration on Timsort:
Timsort is an algorithm created by Tim Peter. This sorting algorithm is used in Python.sort() method, which is a combination of Insertion Sort and Merge Sort. Insertion Sort is an excellent sort for smaller arrays. On the contrary, Merge Sort is suitable for large sets of arrays.  This algorithm is widely used because of its stability. Timsort has a recorded average time complexity of O(nlog(n)). In Timsort, we search for minimum-size ordered sequences and divide the input array into blocks known as "runs" as shown in figure below. We sort those runs using insertion sort one by one and then merge those runs using the combine function used in merge sort. If the size of the array is less than run, then the array gets sorted just by using Insertion Sort. The merge function performs well when size subarrays are powers of two. The idea is based on the fact that insertion sort performs well for small arrays.


# Problem 4:
Python Module Applied: multiprocessing, numpy, scipy, python_speech_features, pydub
Time Series Analysis Algorithm Applied: DTW
New Time Series Analysis Algorithm Applied: FastDTW

## Description:
Dynamic Time Warping (DTW) algorithm is a dynamic programming approach used to analyse and measure the similarity between two-time series data, which may differ in time and speed by calculating the Euclidean distance between data points vector space. DTW is powerful to detect sound patterns of the same kind, particularly sound pattern recognition. In this assignment, we have implemented our own DTW from scratch and tested it with some voice patterns to analyse their DTW distance and compare their similarity.

Python multiprocessing module is being used to analyse and compare different soundtracks to the original soundtrack simultaneously, improving our program performance, time, and speed. Using multiprocessing can shorten time series analysis algorithms and enhance the program. In addition, it shortens analysis time very much. Thus, we can analyse multiple sounds in minimal time.

Numpy is used as the backend of this algorithm to calculate the DTW distance between two-time series data. Numpy is an optimised module that implements multidimensional arrays and matrices that guarantee efficient calculations. We applied numpy to measure the distance by using np.linalg.norm() function.

We used the wavfile module from scipy to read audio files, which returns sample rate (in samples/sec) and data from an LPCM WAV file. The data obtained is used to do time-series analysis, and we also used matplotlib.pyplot to plot and show the waveform of the audio file. It shows the changes in amplitude over a certain amount of time. The signal's amplitude is measured on the y-axis (vertically), while time is measured on the x-axis (horizontally).

To improve our analysis on speech pattern recognition, we applied the python_speech_feature module to extract features of a soundtrack for speech recognition. This library provides common speech features extraction methods for Automatic Speech Recognition (ASR), including Mel Frequency Cepstral Coefficients (MFCC) and filterbank energies. This is a powerful library for voice feature extraction and is proven to improve the accuracy and speed of voice pattern recognition. We applied MFCC to extract voice features before calculating the DTW distance.

To yield better accuracy and efficiency, we separated the original voice file into chunks by splitting on the silence point using the split_on_silence function from pydub.silence module. We found out that the longer the soundtracks, the higher the DTW distance calculated, and the lower the accuracy of our analysis. Furthermore, longer soundtracks also consume a lot of time and resources during analysis. As a human, when we speak, we tend to stop a while before continuing our following sentence. Therefore, splitting on silence could separate a voice track into chunks of sentences spoken that can improve the speed and performance of our analysis.

## Implementation of DTW:
In the pre-processing phase, we first split the original soundtrack into chunks, then input and read the test soundtracks using wavfile.read(). After that, we apply MFCC features extraction on both original soundtrack chunks and test soundtracks. Finally, we are ready to apply our DTW.

In Dynamic Time Warping function, it requires two time-series data to calculate their similarity. Therefore, we first create a two-dimensional array (matrix) according to the lengths of the two-time series to store the cost calculated. Then we need to fill the cost matrix using the formula below:
 
 
After filling up the cost matrix, we need to identify the warping path from the bottom right corner of the matrix and traverse to the top left corner. The traversal path is identified based on the neighbour with minimum value. This path is known as the warping path, consisting of minimum neighbour cost when traversing to the top left corner.

The final time normalised distance is calculated by totalling up the warping path costs and dividing by the length of the warping path. This is known as DTW distance.
  
## Implementation of FastDTW:
FastDTW is a faster implementation of advanced DTW to optimally calculate the time-series difference. This algorithm uses the multilevel approach and can find an accurate warping path in linear time and space. A multilevel approach works well if a significant problem is challenging to solve all at once, but partial solutions can effectively be refined at different levels of resolution. FastDTW is designed based on DTW with three fundamental operations:

a)	Coarsening - Shrink a time series into smaller time series representing the warping path as accurate as possible with fewer data points.
b)	Projection - Find the minimum distance warping path at lower resolution (fewer data points) and use that warp path as an initial guess for a higher resolution's warping path.
c)	Refinement - Refine the warping path projected from a lower resolution through local adjustments of the warp path to improve the accuracy of the warp path at each resolution.

We first reduce the size of a time series by averaging adjacent pairs of points with a factor of two using the recursion approach until the base case reach when one of the input time series has a length less than the minimum size. Then we run the DTW function to calculate the distance and obtain the warping path of the lower resolution to project it on the higher resolution. The projected warping path is used as the heuristic during solution refinement. Refinement finds the optimal warp path in the neighbourhood of the projected path, where the radius parameter controls the size of the neighbourhood. The higher the radius, the better the accuracy of the solution obtained but the higher the complexity.


