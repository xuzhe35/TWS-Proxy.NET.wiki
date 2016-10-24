Welcome to the TWS-Proxy.NET wiki!

Easy to use

subscribe some asstes

`IB_Client client = new IB_Client();

client.add("APPL");
client.add("FB");`

do not worry about asset type

`client.add("EURUSD");
client.add("USDCNH");`

asstes with expire date,like future contracts with specical exchange

`client.add("ES.20161216","GLOBEX");`

complex asset like option on future

`client.add("FOP.CL.20161020.P.47","NYMEX");`

Future option on Curd Oil,expire date on 2016.10.20,Put,Strike price:47

NYMEX is the exchange name

Get price anywhere after subscribe

`var es = client.get("ES.20161020");

var ask = es.Ask;
var bid = es.Bid;

var ask_size = es.Ask_Size;
var bid_size = es.Bid_Size;`

about trade

buy some apple stock

`client.Buy("APPL",3000);`

Sell e-mini sp500 contract to hedge

`client.Sell("ES.20161020",1);`

limite order:

`client.BuyLMT("APPL",100,115);`

cancel the limit order

`var order_id = client.SellLMT("FB",145);

client.CancelOrder(order_id);`

cancel all orders:

`client.CancelAllOrders();`