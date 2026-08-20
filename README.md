\# HBase Product Management



\## Overview



This project demonstrates basic Apache HBase operations using a Product Management dataset.



The project covers table creation, data insertion, data retrieval, scanning, updating, deleting records, range scanning, and table description using HBase Shell.



\## Technologies Used



\* Apache HBase

\* Hadoop

\* HBase Shell

\* Linux/Ubuntu

\* Java



\## HBase Table Structure



\*\*Table Name:\*\* `products`



The table contains two column families:



\### 1. `info`



Contains product-related information:



\* `name`

\* `category`

\* `brand`

\* `price`

\* `rating`

\* `supplier`



\### 2. `inventory`



Contains inventory-related information:



\* `stock`

\* `status`



\## Product Dataset



| Product ID | Product Name   | Category    | Brand   | Price (₹) | Rating | Stock | Status    |

| ---------- | -------------- | ----------- | ------- | --------: | -----: | ----: | --------- |

| P001       | Galaxy A56     | Smartphone  | Samsung |     39999 |    4.5 |    20 | Available |

| P002       | iPhone 15      | Smartphone  | Apple   |     59999 |    4.7 |    18 | Available |

| P003       | Inspiron 15    | Laptop      | Dell    |     54990 |    4.3 |    12 | Available |

| P004       | WH-1000XM5     | Headphones  | Sony    |     29990 |    4.6 |     8 | Low Stock |

| P005       | Watch 4        | Smartwatch  | Samsung |     24999 |    4.4 |    30 | Available |

| P006       | AirPods Pro 2  | Earbuds     | Apple   |     24900 |    4.8 |     5 | Low Stock |

| P007       | Redmi Note 14  | Smartphone  | Xiaomi  |     17999 |    4.2 |    42 | Available |

| P008       | IdeaPad Slim 5 | Laptop      | Lenovo  |     62990 |    4.5 |     7 | Low Stock |

| P009       | Power Bank 20K | Accessories | Mi      |      1999 |    4.1 |    50 | Available |



> P010 was initially inserted and later deleted as part of the delete operation demonstration.



\## Operations Performed



The following HBase operations were performed:



1\. Created the `products` table.

2\. Created the `info` and `inventory` column families.

3\. Inserted product records.

4\. Scanned the complete table.

5\. Retrieved a specific product using `get`.

6\. Retrieved selected columns.

7\. Scanned individual column families.

8\. Performed a row range scan.

9\. Updated product inventory.

10\. Added a new column (`supplier`).

11\. Deleted a specific column.

12\. Deleted a complete row.

13\. Counted the number of rows.

14\. Described the table structure.



\## Example HBase Commands



\### Create Table



```bash

create 'products', 'info', 'inventory'

```



\### Insert Data



```bash

put 'products', 'P001', 'info:name', 'Galaxy A56'

put 'products', 'P001', 'info:category', 'Smartphone'

put 'products', 'P001', 'info:brand', 'Samsung'

put 'products', 'P001', 'info:price', '39999'

put 'products', 'P001', 'info:rating', '4.5'

put 'products', 'P001', 'inventory:stock', '25'

put 'products', 'P001', 'inventory:status', 'Available'

```



\### Retrieve a Product



```bash

get 'products', 'P003'

```



\### Retrieve Selected Columns



```bash

get 'products', 'P003', {COLUMN => \['info:name', 'info:price']}

```



\### Scan a Column Family



```bash

scan 'products', {COLUMN => 'info'}

```



\### Range Scan



```bash

scan 'products', {STARTROW => 'P003', STOPROW => 'P008'}

```



\### Update Data



```bash

put 'products', 'P001', 'inventory:stock', '20'

```



\### Add a Column



```bash

put 'products', 'P003', 'info:supplier', 'Dell India'

```



\### Delete a Column



```bash

delete 'products', 'P003', 'info:rating'

```



\### Delete a Complete Row



```bash

deleteall 'products', 'P010'

```



\### Count Rows



```bash

count 'products'

```



\### Describe Table



```bash

describe 'products'

```



\## Final Result



The `products` table was successfully created and all major HBase CRUD and data retrieval operations were demonstrated.



After deleting product `P010`, the final table contains \*\*9 rows\*\*.



The table contains the following column families:



\* `info`

\* `inventory`



The final table was verified using `describe` and `count`.



\## Screenshots



Screenshots demonstrating the HBase operations are stored in the `screenshots` directory.



\## How to Run



Start HBase:



```bash

start-hbase.sh

```



Open HBase Shell:



```bash

hbase shell

```



Execute the commands available in `hbase\_commands.txt`.



\## Author



HBase Product Management Practical Project



