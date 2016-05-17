Welcome to the ysda-bigdata-als-tool wiki!

### Datasets for testing:
 - [Million Song Dataset Challenge](https://www.kaggle.com/c/msdchallenge): 247753 users, 33670 films, 22884377 ratings  
 - [MovieLens Dataset](http://grouplens.org/datasets/movielens/) 110000 users, 163206 songs, 1450933 ratings  
 - [Book-Crossing Dataset](http://www2.informatik.uni-freiburg.de/~cziegler/BX/) 105283 users, 340556 books, 1149780 ratings  

### Utility description and testing

#### Preprocessing
This operation is needed to transform initial data in format  
\<user\>\<separator\>\<item\>\<separator\>\<rating\>  
into 2 files in format  
\<user\> \<item\>:\<rating\> \<item\>:\<rating\> ...  
and  
\<item\> \<user\>:\<rating\> \<user\>:\<rating\> ...  
This is useful for farther efficient processing.

Examples of commands:  
```
java -Xmx7G -jar ysda-bigdata-als-tool.jar \
    -input data/MovieLensDataset/data.csv \
    -output data/MovieLensDataset/preprocess \
    --preprocess \
    >out/ml-dataset-preprocess.txt
```
```
java -jar ysda-bigdata-als-tool.jar \
    -input data/MillionSongDataset/data.csv \
    -output data/MillionSongDataset/preprocess \
    --separator "\t" \
    --preprocess \
    >out/ms-dataset-preprocess.txt
```

#### Factorization
This operation is used to prepare factorization model using ALS algorithm and save it into file.  
On each iteration utility counts MSE for train data and measures time spent on iteration.  
Factorization can be run in local mode (single or multiple threads) or using Spark.  
Examples of commands:  
```
java -jar ysda-bigdata-als-tool.jar \
    -input data/MovieLensDataset/preprocess/matrix.dat \
    -t-input data/MovieLensDataset/preprocess/transposed-matrix.dat \
    -k 20 \
    --lambda 0.01 \
    -output data/MovieLensDataset/local-als.model \
    --factorize \
    --workers 2 \
    >>out/ml-dataset-factorize.txt
```
```
java -Xmx4G -jar ysda-bigdata-als-tool.jar \
    -input data/MillionSongDataset/data.csv \
    --separator "\t" \
    -k 20 \
    --lambda 0.01 \
    -output data/MillionSongDataset/spark-als.model \
    --factorize \
    --spark \
    --master "local[4]"
    >>out/ms-dataset-factorize.txt
```
Results of some experiments are shown on the figures below:  
[[img/img0.png]]  
[[img/img1.png]]  
[[img/img2.png]]  
[[img/img3.png]]  

#### Ratings prediction
This operation is used to compute ratings for given pairs of users and items using saved model.  
Utility loads model, reads input file in format  
\<user\>\<separator\>\<item\>  
uses model to compute ratings and writes results into output file in format  
\<user\>\t\<item\>\t\<rating\>  

Examples of commands:  
```
java -jar ysda-bigdata-als-tool.jar \
    -input data/MillionSongDataset/data.csv \
    -output data/MillionSongDataset/local-ratings.csv \
    -model data/MillionSongDataset/local-als.model \
    --separator "\t" \
    --ratings \
    >>out/ms-dataset-ratings.txt
```
```
java -jar ysda-bigdata-als-tool.jar \
    -input data/MovieLensDataset/data.csv \
    -output data/MovieLensDataset/spark-ratings \
    -model data/MovieLensDataset/local-als.model \
    --separator "," \
    --spark \
    --ratings \
    --master "local[3]" \
    >>out/ml-dataset-ratings.txt
```