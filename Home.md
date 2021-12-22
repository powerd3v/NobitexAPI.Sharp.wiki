Welcome to the NobitexAPI.Sharp wiki!

to use Package at first you need to create new NobitexClient

`
API_Type type = API_Type.RealAccount;
string key = "your_nobitex_api_key";
var client = new NobitexClient(key, type);
` 