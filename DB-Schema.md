The Sprint 1 Pharamacool DB Schema is as follows:


**SALES:**
* saleid: int <<PK>> (autogen)
* saledate:  datetime
* productid: int <<FK>> (PRODUCTS)
* qtysold: numeric(4)
* saleprice: decimal(6,2)

**PRODUCTS**
* productid: int <<PK>> (autogen)
* pname:  varchar(30)
* pcost:    decimal(6,2)
* pstock:  numeric(6)
