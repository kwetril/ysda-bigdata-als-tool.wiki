Welcome to the ysda-bigdata-als-tool wiki!

### Datasets for testing:
 - [Million Song Dataset Challenge](https://www.kaggle.com/c/msdchallenge): 247753 users, 33670 films, 22884377 ratings  
 - [MovieLens Dataset](http://grouplens.org/datasets/movielens/) 110000 users, 163206 songs, 1450933 ratings  
 - [Book-Crossing Dataset](http://www2.informatik.uni-freiburg.de/~cziegler/BX/) 105283 users, 340556 books, 1149780 ratings  

### Utility description and testing

#### Preprocessing
This operation is needed to transform initial data in format  
\<user\>\<separator\>\<item\>\<separator\>\<rating\>\n  
into 2 files in format  
\<user\> \<item\>:\<rating\> \<item\>:\<rating\> ...  
and  
\<item\> \<user\>:\<rating\> \<user\>:\<rating\> ...  
This is useful for farther efficient processing.

Example of commands:  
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

#### Ratings prediction