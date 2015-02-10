drive
- login 
- create new spreadsheet
- rename 


fitbit
- dev.fitbit.com app setup
- manage my apps > applications i registered
- copy + paste client key + client secret to text file
- or leave open in tab


drive: script editor
- launch script editor 
- file > new > script file
- paste intraday script
- save > rename project dialog > ok
- length of time to look at. from fitbit documentation values are 1d, 7d, 30d, 1w, 1m, 3m 6m, 1y, max.
- run:isConfigured
- authorization required dialog > continue
- request for permission dialog > accept
- run: renderfitbitconfigdialog


fitbit
copy client / consumer key


drive: spreadsheet
configure fitbit dialog > paste consumer key 


fitbit
copy client / consumer secret 


drive: spreadsheet
configure fitbit dialog > paste secret > save configuration


drive: script editor
run > authorize
authorization required dialog > authorize
connect with fitbit dialog, shows read-only access > allow

run > refresh TimeSeries

drive: spreadsheet
shows current day, starting 00:00 

