# Утилиты
## Тест быстрого квадратного корня 
* на python3 `programs\util\test_sqrt.py`
* на c++ `programs\util\test_sqrt.cpp`
## Тест создания соли для пароля
* на python3 `programs\util\saltpass.py`
## Получение текущей схемы базы данных блокчейна
* на python3 `programs\util\pretty_schema.py`
* на c++ `programs\util\schema_test.cpp`
## Создание файловой базы нового плагина основываясь на имени провайдера и его названии
* на python3 `programs\util\newplugin.py provider_name plugin_name`
## Построение графика "10-year supply projection"
* создаем текстовый файл с данными для обработки - код на с++ `programs\util\inflation_model.cpp`
> Explanation of output

> {"rvec":[54000,9000,27000,0],"b":1000,"s":"10000090000"}

> rvec shows total number of VOX satoshis created since genesis for:

> - Content rewards
> - Vesting rewards balancing content rewards
> - Producer rewards
> - Vesting rewards balancing producer rewards
> - Liquidity rewards
> - Vesting rewards balancing liquidity rewards

> b is block number
> s is total supply


> Some possible sources of inaccuracy, the direction and estimated relative sizes of these effects:

> - Missed blocks not modeled (lowers VOX supply, small)
> - Miner queue length very approximately modeled (assumed to go to 100 during the first blocks and then stay there) (may lower or raise VOX supply, very small)
> - Creation / destruction of VOX used to back GOLD not modeled (moves VOX supply in direction opposite to changes in dollar value of 1 STEEM, large)
> - Interest paid to GOLD not modeled (raises VOX supply, medium)
> - Lost / forgotten private keys / wallets and deliberate burning of VOX not modeled (lowers VOX supply, unknown but likely small)
> - Possible bugs or mismatches with implementation (unknown)  

* обрабатывает и переводит график в картинку png код на python3 `programs\util\inflation_plot.py путькфайлу`

> `Total Supply`

> `Content rewards`

> `Producer_rewards`

> `Vesting rewards`


## Получение ключа разработчика для конфигурации ноды без регистрации в блокчейне 
* на c++ `programs\util\get_dev_key.cpp`
> Пример использования (-h для помощи)

> root@kiborgik:/home/kiborgik# get_dev_key wxyz- owner-5
> [{"private_key":"5KJZnAJLuCNnGV7McZuFB6D2Q4ntA1XjVLd6u1k7a**********","public_key":"VOX6YoHyPyqeHgbs6zXd3eZHVheeT4F2BVD5PGr7VRg**********"}

## Подпись блока 
* на с++ `programs\util\sign_digest.cpp`
> struct signing_request
> {
>    fc::sha256                         dig;
>    std::string                        wif;
> };

> struct signing_result
> {
>    fc::sha256                         dig;
>    steemit::protocol::public_key_type key;
>    steemit::protocol::signature_type  sig;
> };
## Подпись транзикации
* на с++ `programs\util\sign_transaction.cpp`
> struct tx_signing_request
> {
>    steemit::protocol::transaction     tx;
>    std::string                        wif;
> };

> struct tx_signing_result
> {
>    steemit::protocol::transaction     tx;
>    fc::sha256                         digest;
>    fc::sha256                         sig_digest;
>    steemit::protocol::public_key_type key;
>    steemit::protocol::signature_type  sig;
> };
## Тесты для блоков (witness)
* на с++ `programs\util\test_block_log.cpp`
## Тесты fixed string
* на с++ `programs\util\test_fixed_string.cpp`
> root@kiborgik:/home/kiborgik# test_fixed_string
> - setting up LUT's
> - checking conversions, size(), comparison operators
> - test_fixed_string_16 found 0 errors
> - setting up LUT's
> - checking conversions, size(), comparison operators
> - test_fixed_string_24 found 0 errors
> - setting up LUT's
> - checking conversions, size(), comparison operators
> - test_fixed_string_32 found 0 errors


## Подпись транзикации
* на с++ `programs\util\sign_transaction.cpp`
## Подпись транзикации
* на с++ `programs\util\sign_transaction.cpp`
## Подпись транзикации
* на с++ `programs\util\sign_transaction.cpp`