# Order JSON Data:
## orderHeader
```
{
"orderId": "order_1",
"orderTypeId": "PURCHASE_ORDER",
"orderName": "Demo_order",
"priority": 0,
"orderDate": "2021-10-15 8:00:00",
"entryDate": "2021-10-15 8:00:00",
"statusId": "ORDER_CREATED",
"currencyUom":"USD"
}
```

## orderItem
```
"orderId": "order_1",
"orderItemSeqId": "0001",
"orderItemTypeId": "PRODUCT_ORDER_ITEM",
"orderItemGroupSeqId": "",
"prodCatelogId":"DemoCatelog",
"quantity":"10",
"unitPrice":"100",
"itemDescription":"tv",
"statusId":"ITEM_CREATED"
```
##Order SQL Query
```
insert into orderHeader (orderId , orderTypeId, orderName , priority, orderDate, entryDate, statusId, currencyUom) valus ('ORDER_1', 'PURCHASE_ORDER', 'Demo_order', '0', '2021-10-15 8:00:00', '2021-10-15 8:00:00', 'ORDER_CREATED', 'USD');
```