# Утилиты

## Создание файловой базы нового плагина основываясь на имени провайдера и его названии
* на python3 `programs\util\newplugin.py provider_name plugin_name`
## Построение графика "10-year supply projection"
* создаем текстовый файл с данными для обработки - код на с++ `programs\util\inflation_model.cpp`
>       Объяснение вывода

>       {"rvec":[54000,9000,27000,0],"b":1000,"s":"10000090000"}

>       rvec показывает общее количество VOX satoshis созданных для:

>       - Content rewards
>       - Vesting rewards balancing content rewards
>       - Producer rewards
>       - Vesting rewards balancing producer rewards

>       b - номер блока
>       s - всего токенов


>       Возможные ошибки в построенной модели:

>       - Пропущенные блоки (lowers VOX supply, small)
>       - Интерес к GOLD и его стоимость не учитывается (raises VOX supply, medium)
>       - Потерянные / забытые private keys / wallets  VOX не моделируются (lowers VOX supply, unknown but likely small)
>       - Возможные баги и упущения (unknown)  

* обрабатывает и переводит график в картинку png код на python3 `programs\util\inflation_plot.py путькфайлу`

>       `Total Supply`

>       `Content rewards`

>       `Producer_rewards`

>       `Vesting rewards`
* Пример работы
![](https://lh6.googleusercontent.com/0yntJWqkkN23P8PexP-dAD2uFMeweVvWh0nH08GoruD8LIVKO2lpDC3F7nQD3RPxGFRw2GLwVHpPcaJNUvTZ=w2560-h974-rw)

## Получение ключа разработчика для конфигурации ноды без регистрации в блокчейне 
* на c++ `programs\util\get_dev_key.cpp`
> Пример использования (-h для помощи)

>       root@kiborgik:/home/kiborgik# get_dev_key wxyz- owner-5
>       [{"private_key":"5KJZnAJLuCNnGV7McZuFB6D2Q4ntA1XjVLd6u1k7a**********","public_key":"VOX6YoHyPyqeHgbs6zXd3eZHVheeT4F2BVD5PGr7VRg**********"}

## Подпись блока 
* код в файле `programs\util\sign_digest.cpp`
* сама программа `programs\util\sign_digest`
* структура запроса
>       struct signing_request
>       {
>          fc::sha256                         dig;
>          std::string                        wif;
>       };
* структура ответа
>       struct signing_result
>       {
>          fc::sha256                         dig;
>          steemit::protocol::public_key_type key;
>          steemit::protocol::signature_type  sig;
>       };

* пример запроса `sign_digest dig wif`

## Подпись транзикации
* код в файле `programs\util\sign_transaction.cpp`
* сама программа `programs\util\sign_transaction`
>       struct tx_signing_request
>       {
>          steemit::protocol::transaction     tx;
>          std::string                        wif;
>       };

>       struct tx_signing_result
>       {
>          steemit::protocol::transaction     tx;
>          fc::sha256                         digest;
>          fc::sha256                         sig_digest;
>          steemit::protocol::public_key_type key;
>          steemit::protocol::signature_type  sig;
>       };

* пример запроса `sign_transaction tx wif`

## Тесты для блоков (witness)
* на с++ `programs\util\test_block_log.cpp`
## Тесты fixed string (shared_string is a string type placeable in shared memory)
* на с++ `programs\util\test_fixed_string.cpp`
* пример работы

>       root@kiborgik:/home/kiborgik# test_fixed_string
>       - setting up LUT's
>       - checking conversions, size(), comparison operators
>       - test_fixed_string_16 found 0 errors
>       - setting up LUT's
>       - checking conversions, size(), comparison operators
>       - test_fixed_string_24 found 0 errors
>       - setting up LUT's
>       - checking conversions, size(), comparison operators
>       - test_fixed_string_32 found 0 errors

## Тест shared mem
* на с++ `programs\util\test_shared_mem.cpp`
## Тест быстрого квадратного корня 
* на python3 `programs\util\test_sqrt.py`
* на c++ `programs\util\test_sqrt.cpp`
## Тест создания соли для пароля
* на python3 `programs\util\saltpass.py`
## Получение текущей схемы базы данных блокчейна
* на python3 `programs\util\pretty_schema.py`
* на c++ `programs\util\schema_test.cpp`
## Тест размера базы блокчейна
* `programs\size_checker`
* пример запроса

>       root@kiborgik:/home/kiborgik# size_checker
