# OpenAPI\Client\TariffsApi



All URIs are relative to https://api.partner.market.yandex.ru, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**calculateTariffs()**](TariffsApi.md#calculateTariffs) | **POST** /v2/tariffs/calculate | Калькулятор стоимости услуг |


## `calculateTariffs()`

```php
calculateTariffs($calculate_tariffs_request): \OpenAPI\Client\Model\CalculateTariffsResponse
```

Калькулятор стоимости услуг

{% include notitle [access](../../_auto/method_scopes/calculateTariffs.md) %}  Рассчитывает примерную стоимость услуг Маркета для каждого товара. В ответе товары идут в том же порядке, что и в запросе.  Итоговая стоимость зависит от того, какие услуги Маркет оказал по заказу.  **Как выбрать параметры расчета**  Для своего магазина укажите идентификатор кампании в `campaignId`. Параметры `sellingProgram` и `currency` не передавайте. [Как узнать идентификатор кампании](../../reference/campaigns/getCampaigns.md).  Используйте `campaignId`, если продаете товары из-за рубежа в Россию или хотите учесть сниженный тариф по подписке. [Как работает подписка для продавцов](https://yandex.ru/support/marketplace/ru/marketing/subscription).  Для расчета без привязки к магазину укажите модель работы в `sellingProgram` вместо `campaignId`. Для Market Yandex Go дополнительно передайте `UZS` в параметре `currency`.  **Как указать график выплат**  Стоимость перевода платежа покупателя (`PAYMENT_TRANSFER`) зависит от частоты выплат и отсрочки. Чтобы рассчитать стоимость для заданного графика, выберите его из таблицы и передайте значения в `parameters`. При расчете по `campaignId` пропустите `frequency` и `paymentDelayWeeks`, чтобы использовать график выплат по договору магазина.  | Продажи | Частота выплат (`frequency`) | Отсрочка в неделях (`paymentDelayWeeks`) | | --- | --- | --- | | В России | `DAILY` | `0` или пропустите параметр | | В России | `WEEKLY` | `1`, `2` или `4` | | Из-за рубежа в Россию по модели `FBS` или `FBY` | `WEEKLY` | `1`, `2` или `4` | | В Узбекистане на Market Yandex Go | `DAILY`, `WEEKLY`, `BIWEEKLY` или `MONTHLY` | `0` или пропустите параметр |  Например, для еженедельных выплат с отсрочкой в 4 недели укажите `WEEKLY` в параметре `frequency` и `4` в `paymentDelayWeeks`.  Если запрос выполнен успешно (`200 OK`), но в списке `tariffs` нет `PAYMENT_TRANSFER`, проверьте, подходит ли график выплат для вашего магазина.  {% include notitle [limit](../../_auto/method_limits/calculateTariffs.md) %}

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('Api-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Api-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\TariffsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$calculate_tariffs_request = new \OpenAPI\Client\Model\CalculateTariffsRequest(); // \OpenAPI\Client\Model\CalculateTariffsRequest

try {
    $result = $apiInstance->calculateTariffs($calculate_tariffs_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TariffsApi->calculateTariffs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calculate_tariffs_request** | [**\OpenAPI\Client\Model\CalculateTariffsRequest**](../Model/CalculateTariffsRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\CalculateTariffsResponse**](../Model/CalculateTariffsResponse.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth](../../README.md#OAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
