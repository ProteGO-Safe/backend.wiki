You can test Infermedica'a API with this proxy using for example cURL:

```sh
curl -X GET https://api.<your domain>/v2/info
{"updated_at":"2020-04-07T15:00:00Z","conditions_count":668,"symptoms_count":1250,"risk_factors_count":128,"lab_tests_count":486}
```