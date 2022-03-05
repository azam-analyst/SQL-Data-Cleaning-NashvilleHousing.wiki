# ### ## # **Welcome to the SQL-Data-Cleaning-NashvilleHousing wiki!**# 

This is a Data cleaning Project in SQL Server Management Studio. The goal of this project is to showcase my SQL skills to do data cleaning for raw datasets which can be manipulated to bring about more organization within the dataset to make the analysis process more efficient.

SQL Queries for cleaning data fields.
1: Standardizing DATE format:The SaleDate column was standardized with the CONVERT function.
The output after the SQL query:

<img width="211" alt="1 saledate" src="https://user-images.githubusercontent.com/96620728/156901045-43032355-673b-4d20-a83d-d0d84f2a32e5.png">

2: SELF Joins: Populating PrpoertyAddress fields which was NULL. In the dataset there were PropertyAddress fields those were null for a certain ParcelID but was not NULL for the same ParcelID. The goal of this self join SQL query was to populate the NULL fields and make sure all the ParcelID fields has the PropertyAddress.
The output after the SQl query:
<img width="412" alt="2 Before" src="https://user-images.githubusercontent.com/96620728/156901136-fdd13a1f-a8fc-4053-95d5-23f93411a220.png">

