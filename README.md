# WareHouse_Analytics_project
Made by SQL Server Management Studio 18
## table of contents
- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Tools](#tools)	
- [Data Cleaning Preparation](#data-cleaning-preparation)
- [Data Analysis](#data-analysis)

## Project Overview

Warehouse Analytics with SQL Server Management Studio
This warehouse analytics project leverages SQL Server Management Studio to analyse sales and product performance,
uncovering trends over time and across dimensions. It includes time-based sales trend analysis (monthly and yearly), 
category and segment insights (cost-based product segments, customer spending, VIP/Regular/New cohorts), 
and comprehensive customer and product reports with key KPIs such as recency, average order value,
and total sales. The outputs will highlight top-selling and most profitable products, revenue-based product segmentation, 
and aggregated KPIs to inform strategic decisions

## Data Sources
 Warehouse Data: The primary dataset used in the analysis consists of
 "gold.dim_customers.csv", "gold.dim_products.csv",  and "gold.fact_sales.csv". 

 ### Tools 
- SQL Server Management Studio 18: Cleansing process 
-[download here](http://micrsoft.com)
- SQL Server Management Studio 18: Make the analysis project

### Data Cleaning Preparation

  We performed the following tasks:
  
  1- data loading and inception
  
  2-Check the quality of the data for each table.

###  Data Analysis
 includes requirements and SQL syntax for each question.    
Find answers to all the following Questions
1)	Find the trend of sales over time
```sql
select sum(sales_amount) total_sales,order_date
from [gold.fact_sales]
where order_date is not null
group by order_date
order by order_date
```
2) Find the sales trend over the years?
```sql
select sum(sales_amount) total_sales, YEAR(order_date) as order_year,
COUNT (distinct customer_key) Num_customer,
SUM(quantity) sold_Qty
from [gold.fact_sales]
where order_date is not null
group by YEAR(order_date)
order by  sum(sales_amount)desc
```
3) Find the sales trend over the month?
```sql
select sum(sales_amount) total_sales, month(order_date) as order_month,
COUNT (distinct customer_key) Num_customer,
SUM(quantity) sold_Qty
from [gold.fact_sales]
where order_date is not null
group by month(order_date)
order by  sum(sales_amount)desc
```
4) Find the sales by year and month?

```sql
select format(order_date,'yyyy-MMM') date,sum(sales_amount) total_sales,
COUNT (distinct customer_key) Num_customer,
SUM(quantity) sold_Qty
from [gold.fact_sales]
where order_date is not null
group by format(order_date,'yyyy-MMM')
order by  format(order_date,'yyyy-MMM') desc
```
5) Find the sales by year and month?
```sql
select year(order_date) year,month(order_date) month,
sum(sales_amount) total_sales,
COUNT (distinct customer_key) Num_customer,
SUM(quantity) sold_Qty
from [gold.fact_sales]
where order_date is not null
group by year(order_date),month(order_date)
order by sum(sales_amount) desc
```
6) Calculate the total sales for each month and the running total of sales over time?
```sql
select order_month,
total_sales, 
SUM(total_sales) over(order by order_month) as running_total_sales
from 
(select DATEPART(MONTH,order_date) as order_month, SUM(sales_amount) total_sales
from [gold.fact_sales]
where order_date is not null
group by DATEPART(MONTH,order_date) 
)t1
```
7) Calculate the total sales for each year and the running total of sales over year ?
```sql
select order_year, total_sales,
sum(total_sales)over(order by order_year) as running_total_sales,
Avg(avg_price) over(order by order_year) as moving_avreage
from
(select DATEPART(year,order_date) order_year,
SUM(sales_amount) total_sales ,
AVG(price) avg_price
from [gold.fact_sales]
where order_date is not null
group by DATEPART(year,order_date) 
)t1
```
8) Analyse the yearly performance of products by comparing the average sales
of the current year by the average sales of the previous year?
```sql
with yearly_product_sales as(
select 
year(f.order_date) order_year,p.product_key,
p.product_name,sum(f.sales_amount) current_sales
from [gold.fact_sales] f
left join [gold.dim_products] p
on f.product_key = p.product_key
where f.order_date is not null 
group by year(f.order_date) ,p.product_name,
p.product_key)
 select order_year,product_name,current_sales,
AVG(current_sales) over (partition by product_name )as avg_sales,
current_sales-AVG(current_sales) over (partition by product_name )as diff_avg,
case when current_sales-AVG(current_sales) over (partition by product_name )>0 then 'above_avg'
     when current_sales-AVG(current_sales) over (partition by product_name )<0 then 'below_avg'
	 else 'on_avg' end as avg_trend,
	 LAG(current_sales) over (partition by product_name order by order_year) prev_year,
	 current_sales-LAG(current_sales) over (partition by product_name order by order_year)diff_prev,
	 case when current_sales-LAG(current_sales) over (partition by product_name order by order_year)>0 then 'increse'
	      when current_sales-LAG(current_sales) over (partition by product_name order by order_year)<0 then 'decrease'
		  else 'equal' end as diff_pre_trend
from yearly_product_sales
```
9) Which category contributes the most to overall sales?
```sql
select t1.category, category_sales, 
sum(category_sales) over() overall_sales,
concat(round((cast(category_sales as float)/sum(category_sales) over()) *100,2),'%') as sales_percent
from
(select p.category, sum(f.sales_amount) category_sales
from [gold.fact_sales] f
left join [gold.dim_products] p 
on f.product_key = p.product_key
group by p.category)t1
order by category_sales desc
```
10) Segment products into cost range and count how many products fall into each segment?
```sql
with t1 as(
select  product_key,product_name,cost,
case when cost between 0 and 100 then 'Below 100'
     when cost between 100 and 500 then '100-500'
	 when cost between 500 and 1000 then '500-1000'
	 when cost between 1000 and 2000 then '1000-2000'
	 else ' > 2000' end cost_range	 
from [gold.dim_products]
group by product_key,product_name,cost)
select  cost_range, count(product_name) num_of_product
from t1
group by  cost_range
```
11) Divide customers into segments according to their spending behaviour,
-VIP spending more than $4000 and has at least 12 months of history, regular spending less $4000 and 
-at least more than 12 months history, new with less than 12 months history,
-Find the total number of customers for each group
```sql
with customer_segment As(
select c.customer_key, sum(s.sales_amount) total_spending,
MIN(order_date) as first_order, MAX(order_date) as last_date , 
DATEDIFF(month,MIN(order_date),MAX(order_date)) time_history
from [gold.fact_sales] s
left join [gold.dim_customers] c
on s.customer_key = c.customer_key
group by c.customer_key
)
 select cutsomer_categoryies,count(*) total_customer 
 from(select customer_key, total_spending,
case when total_spending > $4000 and time_history >= 12 then 'VIP'
      when total_spending < $4000 and time_history >= 12 then 'Regular'
	  else  'New'
	   end as cutsomer_categoryies
	  from customer_segment)t
	  group by cutsomer_categoryies
	  order by count(customer_key)desc
```
12)-Make a customer Report, and answer these questions
	 -2-find all essential information about customers' names, ages, and transaction details
	 -3--segment customers into (VIP-Regular-New) and view them age groups
	 -4-find total orders, total sales, total sold quantity, total products, time history.
	 -5-calculate KPIs 
	 -recency(months since last order)
	-average order value
	-average monthly spend

```sql
with customer_base_table As
     (
	 select s.order_date,s.order_number,s.sales_amount ,s.product_key,
	        s.quantity,c.customer_key,c.customer_number,
			CONCAT(c.first_name,' ',c.last_name) customer_name,
			DATEDIFF(year,c.birthdate,GETDATE()) Age 
	 from [gold.fact_sales] s
	 left join [gold.dim_customers] c
	 on s.customer_key= c.customer_key
	 where s.order_date is not null),
customer_segmentation As
        (select   customer_key,customer_number,
			 customer_name, Age,
		SUM(sales_amount) total_sales,SUM(quantity)total_quantity,
		count(distinct product_key) total_orders,
		    case when Age < 30 then '<30'
			     when Age Between 30 and 39 then '30-39'
				 when Age Between 40 and 49 then '40-49'
				 when Age Between 50 and 59 then '50-59'
				 when Age  Between 60 and 69 then '60-69'
				 when  Age Between 70 and 79 then '70-79'
				 else 'above 80' end as Age_group,
		cast(DATEDIFF(month,min(order_date),MAX(order_date))as float)as life_time,
		max(order_date) last_month_order
		from customer_base_table 
		group by customer_key,customer_number,
			    customer_name, Age)
select    customer_key,customer_number,customer_name, Age, Age_group,total_sales,
	      case when total_sales > 4000 and life_time >= 12  then 'VIP'
		   when total_sales < 4000 and life_time >= 12  then 'Regular'
			  else 'New' end as customer_categories ,
			  case when total_sales = 0 then 0 
			       else  total_sales / total_orders  end as Avg_per_order,
			  DATEDIFF(month,last_month_order,GETDATE()) as since_last_order,
			  case when life_time = 0 then total_sales 
			  else round(total_sales / life_time,2)  end as avg_monthly
			 from customer_segmentation
	```	
13) Make a product Report, and answer these questions
1. Gather essential fields like product_name, category, subcategory, and cost.
2. Find the top 10 sold products. 
3. Find the most profitable product.
4. Segment products by revenue to identify high, performance /mid or low-performance
	3. Aggregated products KPIs like
          -total sold quantity, total orders, total sales	
```sql
with product_base_table as(
select s.order_number, order_date,  s.product_key,s.sales_amount,
	   s.quantity,s.price,s.customer_key,  p.product_name,p.category,
	   p.subcategory,p.cost,p.product_line 
from  [gold.fact_sales] s
left join [gold.dim_products] p 
on s.product_key = p.product_key
where   s.order_date is not null
) 
 select product_key,product_name,
	   category,subcategory,
       COUNT(distinct order_number) total_orders,
      SUM(sales_amount) total_sales,
      SUM(quantity) total_quantity,
      count(distinct customer_key) total_customer,
      SUM(cost) total_cost,
	  SUM(sales_amount)  -  SUM(cost) as total_profit,
 ---segment the profit into categories
	 case when SUM(sales_amount)  -  SUM(cost)  > 450000 then 'high_profit'
	      when SUM(sales_amount)  -  SUM(cost) >  200000 and
		  SUM(sales_amount)-SUM(cost) < 450000  then 'mid_profit'
		  else  'low_profit'  end as profit_segment	
from product_base_table
group by product_key,product_name,category,     subcategory, product_line 
  order by total_profit desc
```
