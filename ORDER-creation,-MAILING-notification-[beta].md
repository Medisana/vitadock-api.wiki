Your application can send orders to our sales team. We will send the package (e.g. VitaDock devices) then directly to the end customer. We will notify using the monitoring URL of your application once the package is sent and you can acquire additional information about the order (e.g. transaction number, date, passwords, additional notes) using our mailing interface.

You can access the order and mailing interfaces similarly to the other modules using the data/order and data/mailing URL together with your valid access tokens.

_Please note that you also have to configure your access rights properly:_

1. Add a desired access right for ORDERS (WRITE, VALIDITY 1, AMOUNT 1, NO READ, SUBSCRIPTION)
2. Add a desired access right for MAILINGS (READ, NO WRITE, SUBSCRIPTION)

ORDER interface supports <b>Data store</b> and <b>Data store (multiple entries)</b>.

MAILING interface supports <b>Data retrieval</b> and <b>Data sychronization</b>