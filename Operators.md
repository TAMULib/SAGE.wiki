
# Operators

SAGE's Operators are used to manipulate the data contained in Solr fields during a Job to ensure the desired values are written to the target Solr Core.

Operator management is handled on the "Operator Management" tab of the administration second of CAP's user interface.

[[screenshots/operators/mapping-operator/operator-management.jpg|Operator Management]]

## Mapping Operator

The Mapping Operator is useful for transforming a list of initial values in a field into a list of corresponding mapped values.

An example scenario would be if a field contained months of the year in a abbreviated form and you would like to convert them into full months.

| Initial Value  | Mapped Value |
|----------------|--------------|
| Jan            | January      |
| Feb            | February     |
| Mar            | March        |
| Apr            | April        |
| May            | May          |
| Jun            | June         |
| Jul            | July         |
| Aug            | August       |
| Sep            | September    |
| Oct            | October      |
| Nov            | November     |
| Dec            | December     |


### Creation
To create a new Mapping Operator, open the "Create Operator Modal" by clicking the "New" button while on the Operators tab of the management view.

[[screenshots/operators/mapping-operator/create-operator-modal.jpg|New Operator]]
### Creation of Operator
Example: Translating ISO language code to plain English

<img width="1168" alt="SAGE_ISO_LANG_OP" src="https://user-images.githubusercontent.com/10436265/163204893-72e03b9b-cbfe-4d12-9a6c-2fd424b4b4d1.png">
###Updating an existing Operator
<img width="1167" alt="Update_opreator" src="https://user-images.githubusercontent.com/10436265/163206273-1d640429-b838-4af5-9131-eee6a77452a1.png">

###Deleting Existing Operator
Clicking on the delete icon would pop up a `Confirm Modal` to ensure the deletion of the Mapping Operator
<img width="599" alt="Delete_Operator" src="https://user-images.githubusercontent.com/10436265/163206467-21eb42d9-d8b0-4d43-9363-2a82329f148f.png">

