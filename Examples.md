## Get Targets

```php
VWS::getTargets();
```
=>
```php
[
    "status" => 200,
    "body" => '{"result_code":"Success","transaction_id":"55a37243e36847028f8e4af146b7df41","results":["9150c85aba8a4105b0d1a79f00db9e03","7cdc64496d0440a3b99c87fa1693ac29","23ac317d8b52471782022be82084ff85","aa792b8d41c64f159c7b58ceddc096a4","d3b5d849fa284eed926ac4751f4f4542"]}',
]
```
## Get Target

```php
VWS::getTarget('9150c85aba8a4105b0d1a79f00db9e03');
```
=>
```php
[
    "status" => 200,
    "body" => '{"result_code":"Success","transaction_id":"b4fb0409932a47ee9695c186cb4e69c7","target_record":{"target_id":"9150c85aba8a4105b0d1a79f00db9e03","active_flag":true,"name":"new_name","width":320,"tracking_rating":5,"reco_rating":""},"status":"success"}',
]
```