# # BusinessSettingsDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**warehouse_model** | [**\OpenAPI\Client\Model\BusinessWarehouseModelType**](BusinessWarehouseModelType.md) |  | [optional]
**only_default_price** | **bool** | Определяет, какие цены можно установить методом [POST v3/businesses/{businessId}/offer-prices/update](../../reference/prices/updateOfferPrices.md).  * &#x60;true&#x60; — только общую цену для всех магазинов. Передайте товар без &#x60;campaignId&#x60; в элементе &#x60;offers&#x60; * &#x60;false&#x60; — общую цену или цену отдельного магазина. Для общей цены опустите &#x60;campaignId&#x60;, для цены магазина укажите его &#x60;campaignId&#x60; в элементе &#x60;offers&#x60; | [optional]
**currency** | [**\OpenAPI\Client\Model\CurrencyType**](CurrencyType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
