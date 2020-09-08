# Calculating w-scores
Functions described here:
* calcWScore() - get w-scores given a control group and subject group

## Usage
calcWScore( controlData, subjectData, target, predictors )

### Parameters
* controlData - data frame used to create the model
* subjectData - data frame of data to calculate w-scores for
* target - string name of variable to predict (left hand side of equation)
* predictors - equation to predict the target (right hand side of equation)
* Returns - a vector of w-scores (length=nrows(subjectData))

## Example

```R
cValue = sample(40,20)                   # random control values
Group = factor( sample(2,20,replace=T)) # random 2-level control group
cVar =  sample(40,20)+20                 # random continuous control variable
sValue = sample(40,10)
sGroup = factor( sample(2,10,replace=T))
sVar = sample(40,10)+20
cData = data.frame(Value=cValue, Group=cGroup, Var=cVar)
sData = data.frame(Value=sValue, Group=sGroup, Var=sVar)
sData#wScore = calcWScore( cData, sData, 'Value', 'Group + Var')
```