* Process multiple records
* Still have governor limits but can handle
* * Larger # of records
* * More complex logic with longer processing times
* Combine with scheduled Apex for repeating jobs

# Common Use Cases
* Data cleansing / deduplication / matching / archival
* Sync data with an external system
* Updating Lead protection based on Sales Rep activity
* Updating a field on all Accounts
* Updating sharing tables

# Batch Apex Scaling Issues
* Scaling limits
* * Large numbers of records
* * Complex business logic
* * Large data cache/state
* No parallel processing
* Performance varies with system load


# Batch Apex ISV Specific Issues
* Limit of 5 active batch processes (Running and queued batches)
* No automatic retries
* Failures are often silent
* No centralized monitoring


# How Can Batches Fail?
* Too many other batches are running
* Validation rules or trigger causes your DML to fail
* Record volumes have greatly increased
* Batches can get accidentally unscheduled


# How Can Customers Detect Issues?
* Apex jobs log shows some of the failures
* Failures can inaccurately identify root cause
* Unscheduled jobs never appear in the Apex Jobs log


# How do Customers Handle Errors?
* Ignore it
* Reschedule failed or cancelled batch jobs
* Identify errors and call ISV


Some Code: https://github.com/sfdc-alexwong/isv-batch-monitor

Credits: Alex Wong - Senior ISV Technical Evangelist