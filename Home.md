**Welcome to the SQL-Data-Cleaning-NashvilleHousing wiki!**

This is a Data cleaning Project in SQL Server Management Studio. The goal of this project is to showcase my SQL skills to do data cleaning for raw datasets which can be manipulated to bring about more organization within the dataset to make the analysis process more efficient.

SQL Queries for cleaning data fields.

1: Standardizing DATE format:
The SaleDate column was standardized with the CONVERT function.
The output after the SQL query:

<img width="211" alt="1 saledate" src="https://user-images.githubusercontent.com/96620728/156901045-43032355-673b-4d20-a83d-d0d84f2a32e5.png">

2: SELF Joins: Populating PrpoertyAddress fields which was NULL:

 In the dataset there were PropertyAddress fields those were null for a certain ParcelID but was not NULL for the same ParcelID. The goal of this self join SQL query was to populate the NULL fields and make sure all the ParcelID fields has the PropertyAddress. The ISNULL function was used in the self join to update the PropertyAddress fields having NULL values.

The output after the SQl query:

<img width="412" alt="2 Before" src="https://user-images.githubusercontent.com/96620728/156901136-fdd13a1f-a8fc-4053-95d5-23f93411a220.png">


3. Splitting PropertyAddress Column:

Two new columns were added in the dataset named PropertySplitAddress and PropertySplitCity. Then SUBSTRING and CHARINDEX function were used in the SQL query to split the PropertyAddress column into two new column with UPDATE statement. 

The Output after SQL query:

<img width="337" alt="3 Propertyaddress" src="https://user-images.githubusercontent.com/96620728/156901388-9b05df34-864b-4d45-8b20-3940296ff531.png">


4.Splitting OwnerAddress Column:


Three new columns were added in the dataset named OwnerSplitAddress,OwnerSplitCity and OwnerSplitState. Then PARSENAME function were used in the SQL query with REPLACE OwnerAddress data field delimiter from ',' to '.' to split the PropertyAddress column in to three new columns with the UPDATE statement.

The output after SQL query:

<img width="403" alt="4 Owneraddress" src="https://user-images.githubusercontent.com/96620728/156901517-09baca99-df27-499c-915c-5d70c667350b.png">


5.CASE statement to change Y and N to Yes and No:

In the original dataset it was found there were 52 'Y' and 399 'N' along.With the CASE statement in SoldAsvacant column all the 'Y' and 'N' were replaced with 'Yes' and 'No'. 


Before the CASE statement:

<img width="161" alt="5 before case" src="https://user-images.githubusercontent.com/96620728/156901571-24c46048-54fb-42f6-9c07-55f1bde4cb88.png">


After the CASE statement:

<img width="179" alt="5 aftercase" src="https://user-images.githubusercontent.com/96620728/156901577-cd9fe2ed-d894-4593-82f8-7e4377589a6d.png">


6.Removing Duplicate values with CTE:

With ROW_NUMBER function in the CTE all the fields having more than 1 count was deleted resulting in removing same data present more than once in the dataset.

Before the SQL query:

<img width="299" alt="6 row_number_before" src="https://user-images.githubusercontent.com/96620728/156901650-b0de0835-9ce3-4622-9f44-f8e5286e71cd.png">

After the SQL query to remove duplicates:

<img width="311" alt="6 row_number_after" src="https://user-images.githubusercontent.com/96620728/156901662-aee2d623-e82a-45cd-9dbf-cc18263953e8.png">


7. Finally the unused columns were deleted with DELETE statement which were manipulated in the data cleaning process.


