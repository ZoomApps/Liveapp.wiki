## Inserting a Record

> ## **INSERT** ( table, values, callback, trigger, ignoreExisting )

> **table** - String - Database table to insert into  
**values** - Object - Columns and values to populate. All primary keys and manditory fields must be specified  
**callback** - Function - (Optional) Returns the inserted Record object  
**trigger** - Boolean - (Optional) Trigger the OnInsert trigger of the table. Defaults to true  
**ignoreExisting** - Boolean - (Optional) If the record already exists, don't display the error message  

### Example Usage

    Application.RunNext(function(){  
      INSERT("Student", {ID: 3, "First Name": "John", "Last Name": "Doe"}, function(rec){
        //rec will contain the inserted record
      });
    },null,null,true);