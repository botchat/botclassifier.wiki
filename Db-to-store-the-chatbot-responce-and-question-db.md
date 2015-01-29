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