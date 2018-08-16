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

> {"rvec":["929159090641","8360617424769","929159090641","8360617424769","197985103985","1780051544865","195077031513","1755693283617","179687790278","1615357001502"],"b":68585000,"s":"24303404786580"}

> rvec shows total number of STEEM satoshis created since genesis for:

> - Curation rewards
> - Vesting rewards balancing curation rewards
> - Content rewards
> - Vesting rewards balancing content rewards
> - Producer rewards
> - Vesting rewards balancing producer rewards
> - Liquidity rewards
> - Vesting rewards balancing liquidity rewards

> b is block number
> s is total supply


> Some possible sources of inaccuracy, the direction and estimated relative sizes of these effects:

> - Missed blocks not modeled (lowers STEEM supply, small)
> - Miner queue length very approximately modeled (assumed to go to 100 during the first blocks and then stay there) (may lower or raise STEEM supply, very small)
> - Creation / destruction of STEEM used to back SBD not modeled (moves STEEM supply in direction opposite to changes in dollar value of 1 STEEM, large)
> - Interest paid to SBD not modeled (raises STEEM supply, medium)
> - Lost / forgotten private keys / wallets and deliberate burning of STEEM not modeled (lowers STEEM supply, unknown but likely small)
> - Possible bugs or mismatches with implementation (unknown)  

* обрабатывает и переводит график в картинку png код на python3 `programs\util\inflation_plot.py путькфайлу`

> `Total Supply`

> `Content rewards`

> `Producer_rewards`

> `Vesting rewards`

> `Liquidity rewards`

## Получение ключа разработчика для конфигурации ноды без регистрации в блокчейне 
* на c++ `programs\util\get_dev_key.cpp`
## Тест быстрого квадратного корня 
* на python3 `programs\util\test_sqrt.py`
## Тест быстрого квадратного корня 
* на python3 `programs\util\test_sqrt.py`