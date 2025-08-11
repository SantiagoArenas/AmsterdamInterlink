# INTERLINK DATA CLEANING PROCESS
This repository exists to document all the processes that need to take place in order to clean up data from Interlink exports, as well as being re-usable in the future. 
Some interesting findings are inclueded, which are to be taken down after the weekly meeting on Wednesday, as this repository is public.
## DATA CLEANING PROCESS
- The first challenge is naming the donors appearing in the files, as if the donor is a person there would be values appearing under 'NAME_FIRST' and 'NAME_LAST', whereas a company that donates would have its name under 'NAME_COMPANY' and further information in 'NAME2'.
  - This is all accounted for, and unified under a new column 'NAME' in the code. Notably, there are no missing values after the transformations.
- The next major challenge is dealing with the 192 columns, with many containing no values at all or redundant information. A new filter for the 11 columns that matter is called columns_old, to be renamed later.
- There are two main exports that the code produces, all in the outputs folder.
  - *interlink_no_last_payments.csv* containing all rows that have no LAST_PAYMENT_DATE (all of these have no LAST_PAYMENT_AMOUNT either). 
    - No further action is taken with them, as it is understood that something needs to be done with these cases. 
    - At the time of first running the code, some *997* cases are found.
  - *interlink_final_file.csv* a file that undergoes processes detailed below and is ready to be ingested into other platforms like ActiveCampaign.
- The columns are renamed to better reflect their purpose. Namely:
  - CTIME -> CREATION_DATE. It is understood that the date is the only important parameter, so time is excluded.
- There are lots of missing email fields. Therefore a generic email + mask is assigned to them:
  - The generic email is generic+'n'@example.com. This can easily be changed to any other email address.
  - The mask (+n) is a number from 1 incrementing (+1) each time there is a missing email. All of the emails will be forwarded to the generic email address, although it will contain the mask in the address for traceability purposes.
- In order to track the donors which are still active, a new row is created "STATUS", which can take the values:
  - ACTIVE: RENEWAL_DATE is later than today.
  - EXPIRED: RENEWAL_DATE is earlier than today.
    - Using EXPIRED + RENEWAL_DATE is very much a possibility with ActiveCampaign to reach those donors who have stopped donacting.
## FINDINGS 
- This data source is extremely hard to work with, as you can see with the number of steps needed to extract useful information. There is a very real possibility that I have missed fields that contain useful information in the filtering process, although I have checked several times.
- The amount of records without past payment information is concerning. More than half. All of these have no LAST_PAYMENT_AMOUNT either.
![No payment info](./img/last_payment_date_distribution.png)
- Payment terms are pretty confusing when grouping by month.
![Terms by month](./img/last_payment_term_distribution.png)
- A third of the records have STATUS=EXPIRED.
![Records expired](./img/status_distribution.png)