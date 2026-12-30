# # CalculateTariffsParametersDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **int** | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.  Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:  * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.  ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. | [optional]
**selling_program** | [**\OpenAPI\Client\Model\SellingProgramType**](SellingProgramType.md) |  | [optional]
**frequency** | [**\OpenAPI\Client\Model\PaymentFrequencyType**](PaymentFrequencyType.md) |  | [optional]
**payment_delay_weeks** | **int** | Отсрочка выплат в неделях.  Если передаете &#x60;paymentDelayWeeks&#x60;, обязательно укажите &#x60;frequency&#x60;.  Для ежедневных выплат (&#x60;DAILY&#x60;) в России и для любого графика выплат на Market Yandex Go в Узбекистане передайте &#x60;0&#x60; или пропустите параметр.  Для еженедельных выплат (&#x60;WEEKLY&#x60;) в России укажите &#x60;1&#x60;, &#x60;2&#x60; или &#x60;4&#x60;. Это правило действует и при продажах из-за рубежа в Россию по модели &#x60;FBS&#x60; или &#x60;FBY&#x60;. | [optional]
**currency** | [**\OpenAPI\Client\Model\CurrencyType**](CurrencyType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
