# Conceptual Design And Product Architecture 

## Functions identified : 
|SI NO|FUNCTIONS|
|-|-|
|1.|The arm of the bot should move to and fro.|
|2.|The bot should be able to hold the striker.|
|3.|The bot should be able to hit the coin with some impactful force.|
|4.|The bot should be able to give an alert after hitting.|
|5.|The arm of the bot should regain its original position.|

***

## Function Tree : 
![new](https://user-images.githubusercontent.com/59957940/79194882-fae1c080-7e4a-11ea-8a51-c18df8b32ecd.PNG)

***

## Functional Clustering : 
![new2](https://user-images.githubusercontent.com/59957940/79194894-ffa67480-7e4a-11ea-8fd5-82cbb9787fd4.PNG)

***

## Sub Systems Identified : 
  1. Holding unit

  2. Movement Unit

  3. Casing Unit

***

## Morphological chart :

![IMG-20200206-WA0001](https://user-images.githubusercontent.com/59957940/73921123-cbfc1b00-48ec-11ea-8b5e-f0e9b47c4ba7.jpg)

***
## Concept Selection : 

## **CONCEPT 1**

![20200206_124351 (1)](https://user-images.githubusercontent.com/59957940/73915899-4bd0b800-48e2-11ea-9b62-9e693c467a54.jpg)

## **CONCEPT 2**

![IMG-20200206-WA0004](https://user-images.githubusercontent.com/59957940/73921412-4af15380-48ed-11ea-9270-4bce8d6a14da.jpg)

## **CONCEPT 3**

![WhatsApp Image 2020-04-13 at 9 49 29 PM](https://user-images.githubusercontent.com/59957940/79194273-e94be900-7e49-11ea-96ce-1e8dfd79100a.jpeg)

## **CONCEPT 4**

![IMG-20200206-WA0003](https://user-images.githubusercontent.com/59957940/73921568-9c014780-48ed-11ea-9f96-d5c3d262b897.jpg)

## Weightage to objectives : 
     
|Sl no|Objectives|Weightages|
|-|-|-|
|1.|Semi-automatic bot|8|
|2.|Portability|9|
|3.|User friendly|8|
|4.|Accept user commands|9|

## PUGH chart : 

|**Objectives**|**Concept 1**|**Concept 2**|**Concept 3**|**Concept 4**|
|-|-|-|-|-|
|1.Semi-automatic bot|Datum|0|0|0|
|2.Portability|Datum|+|++|+|
|3.User friendly|Datum|+|++|+|
|4.Accept user commands|Datum|+|+|+|
|+ Score|-|34|44|26|
|- Score|-|0|0|0|
|Total|-|34|44|26|

## Justification : 
|**Concepts**|**Objectives**|**Score given**|**Justification**|
|-|-|-|-|
|**Concept 1**|Semi-automatic bot|Datum|It is a semi-automatic bot.|
||Portability|Datum|It is not very much portable because the movement is only linear.|
||User friendly|Datum|It is user friendly.|
||Accept user commands|Datum|It accepts user commands.|
|**Concept 2**|Semi-automatic bot|0|It is a semi-automatic bot.|
||Portability|+|Only linear movement is possible.|
||User friendly|+|It is user friendly.|
||Accept user commands|+|User can give commands easily.|
|**Concept 3**|Semi-automatic bot|0|It is a semi-automatic bot.|
||Portability|++|Movement in this bot can be seen in all directions because of wheels present.|
||User friendly|+|It is user friendly.|
||Accept user commands|++|It can be easily controlled with any of the controlling devices.|
|**Concept 4**|Semi-automatic bot|0|It is a semi-automatic bot.|
||Portability|+|The bot can only move in one direction.|
||User friendly|+|The bot can be used by any age group.|
||Accept user commands|+|It will run on the commands given by the user through any input source.|

## Selected Design : 

### By above scores and the advantages we have chosen the following concept  
![WhatsApp Image 2020-04-13 at 9 49 29 PM](https://user-images.githubusercontent.com/59957940/79194273-e94be900-7e49-11ea-96ce-1e8dfd79100a.jpeg)