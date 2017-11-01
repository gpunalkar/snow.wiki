# Transform Event Scripts

Transformation events occur during the process of transforming an import set table onto a target table. Transformation Event Scripts modify the transformation behavior at different points in the transformation process.

The When choices are:

* **onStart:** executes at the start of an import before any rows are read
* **onAfter:** executes at the end of a row transformation and after the source row has been transformed into the target row and saved
* **onBefore:** executes at the start of a row transformation and before the row is transformed into the target 
* **onChoiceCreate:** executes at the start of a choice value creation before the new choice value is created
* **onComplete:** executes at the end of an import after all rows are read and transformed
* **onForeignInsert:** executes at the start of the creation of a related, referenced record before the record is created
* **onReject:** executes during foreign record or choice creation if the foreign record or choice is rejected. The entire transformation row is not saved.

* **Question:** Why do you have to load data into the staging table to test again?

  **Answer:** When a Transform Map is run, the rows in the staging table are marked as processed and cannot be used to transform again. Load data into the staging table before running any Transform Map.

