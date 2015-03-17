## Here we will save the responses form the chat bot into db .
**NOTE** *:- This db schema tend to change further as progress will be done* 

# botquestion 

_This Table will store info against the set of question that can be asked to the chat bot_
_and **botquesweight** is the column describe possibility of same reply from chatbot higher the weight greater_
_the possibility of same answer_  


botquesid    | botques               | botquesweight 
------------ | --------------------- | -------------
1            | how are you?          | 2
2            | are you good thinker? | 1
3            | i like know more about you | 2
4            | hi                    | 1


# botresponse

_This table store Responces from the chatbot for an question asked from the **botquestion** table_

botresid     | botres                | botresweight   
------------ | --------------------- | -------------- 
1            | hi          | 1 
2            | yes | 2 


# botquesres

_this is third table that shows relation between the **botresponse** and **botquestion** ._

quesresid     | forbotresid          | forbotquesid   
------------ | --------------------- | -------------- 
1            | 1    | 4 
2            | 2 | 2
3  | 2 | 3 


this the db regarding chat with bot an another bot
i.e our bot chat with another bot for collecting the logs and create its db<br/>
eg : chat

 ```our bot   : hi                     =>  botquesid = 4  at this time botquesweight = 1```<br/>
 ```cloud bot : hi                     =>  botresid = 1  at this time  botresweight = 1```<br/>
 ```our bot   : how are you?           =>  botquesid = 1 at this time  botquesweight = 1```<br/>
 ```cloud bot : yes                    =>  botresid = 2  at this time  botresweight = 1```<br/>
 ```our bot   : are you good thinker?  =>  botquesid = 2  at this time botquesweight = 1```<br/>
 ```cloud bot : yes                    =>  botresid = 2  at this time  botresweight = 2(here its added  response wt.)```<br/>
 ```continue...... chat```<br/>

There is third table **botresponse** which  maps between 
multiple questions has same response 

AT this time i am blocked on upto what limit the our bot should chat...
for current i think 20 question our enough 

**Note:- this db is to collect the bot response *not for the classifier* current** 
**we need more analysis regarding it to classify the bot then human** 

**We can use this [http://www.nltk.org/](NLKT) library the know about the response**   