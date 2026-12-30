# # UpdateOfferPricesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offers** | [**\OpenAPI\Client\Model\OfferPriceUpdateDTO[]**](OfferPriceUpdateDTO.md) | Список изменений цен. Один элемент изменяет общую цену товара или его собственную цену в одном магазине.  Для одного &#x60;offerId&#x60; можно передать разные &#x60;campaignId&#x60; и общую цену без &#x60;campaignId&#x60;. Если одна пара «товар и цель обновления» повторяется, все ее вхождения отклоняются с кодом &#x60;DUPLICATE_OFFER&#x60;. Элементы с другими целями обрабатываются независимо. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
