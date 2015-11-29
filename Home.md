Welcome to the CoinChangeApp wiki!
##Requirements
1. Java should be of latest 1.8 version, if there is an enviornment variable JAVA_HOME, please set it to 1.8 or set JAVA_HOME in the command prompt session opened
2. ports 8004 and 8005 should be available and free for use
3. Internet connectivity is required to download the dependencies from mavenCentral using gradle

##Steps to follow to run the app
1. Source zip attached. If it cant be downloaded, please download the source zip from https://github.com/praveengs/CoinChangeApp 
2. Unzip the files into a local directory
3. Open a command prompt and change into the directory
4. run the following command
   gradlew.bat build
5. Followed by the following command
   gradlew runApp
6. http://localhost:8004/ should now point to the landing page
7. Give the currency and the amounts to validate against.

##Additional Tests
For pound currency the following should work
123p = 1 x £1, 1 x 20p, 1 x 2p, 1 x 1p
£12.34 = 6 x £2, 1 x 20p, 1 x 10p, 2 x 2p

For the imaginary currency the following should work
123q = 1 x Q1, 1 x 32q, 1 x 16q, 1 x 8q, 1 x 2q, 1 x 1q
Q5-63q = 2 x Q2, 1 x Q1, 1 x 32q, 1 x 16q, 1 x 8q, 1 x 4q, 1 x 2q, 1 x 1q

Others can be tested as well
Pounds - Valid
432 (432), 213p (213), £16.23p (1623), £14 (1400), £54.04 (5404), £23.33333 (2333), 001.41p (141).
Pounds - Invalid
0, 13x, 13p.02 , £p 

QCurrency -Valid
432 (432), 213q (213), Q3-23q (215), Q5 (320), Q2-45 (175), 1-23 (87), 2-11q (139)
QCurrency -InValid
Q2-x5q (invalid character), Qq (missing value)


