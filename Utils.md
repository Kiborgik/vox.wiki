# Утилиты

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
> - Creation / destruction of VOX used to back GOLD not modeled (moves VOX supply in direction opposite to changes in dollar value of 1 VOX, large)
> - Interest paid to GOLD not modeled (raises VOX supply, medium)
> - Lost / forgotten private keys / wallets and deliberate burning of VOX not modeled (lowers VOX supply, unknown but likely small)
> - Possible bugs or mismatches with implementation (unknown)  

* обрабатывает и переводит график в картинку png код на python3 `programs\util\inflation_plot.py путькфайлу`

> `Total Supply`

> `Content rewards`

> `Producer_rewards`

> `Vesting rewards`
* Пример работы
![](https://lh6.googleusercontent.com/0yntJWqkkN23P8PexP-dAD2uFMeweVvWh0nH08GoruD8LIVKO2lpDC3F7nQD3RPxGFRw2GLwVHpPcaJNUvTZ=w2560-h974-rw)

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
## Тесты fixed string (shared_string is a string type placeable in shared memory)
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
> root@kiborgik:/home/kiborgik# size_checker
> 1303236ms th_a       main.cpp:81                   main                 ] witnesses.back() - witnesses.front(): 835
> 1303236ms th_a       main.cpp:82                   main                 ] 60*60*24*30/50: 51840
> 1303236ms th_a       main.cpp:83                   main                 ] "deviation: ": deviation:  (60*60*24*30/50-witnesses.front())/(60*60*24*30/50.0): 0.00690586419753086
> 1303237ms th_a       main.cpp:85                   main                 ] witnesses: [51482,51484,51490,51515,51518,51524,51545,51602,51639,51652,51665,51677,51693,51701,51718,51718,51728,51734,51737,51751,51753,51815,51836,51836,51851,51857,51860,51879,51886,51900,51903,51926,51937,51945,51962,51967,51971,51985,51999,52008,52020,52034,52043,52059,52060,52063,52223,52257,52275,52317]
> [
>    {"name":"steemit::protocol::report_over_production_operation","mem_size":368,"wire_size":223},
>    {"name":"steemit::protocol::account_create_with_delegation_operation","mem_size":328,"wire_size":87},
>    {"name":"steemit::protocol::account_create_operation","mem_size":288,"wire_size":70},
>    {"name":"steemit::protocol::account_update_operation","mem_size":280,"wire_size":38},
>    {"name":"steemit::protocol::pow_operation","mem_size":248,"wire_size":213},
>    {"name":"steemit::protocol::pow2_operation","mem_size":216,"wire_size":57},
>    {"name":"steemit::protocol::comment_operation","mem_size":192,"wire_size":7},
>    {"name":"steemit::protocol::recover_account_operation","mem_size":152,"wire_size":14},
>    {"name":"steemit::protocol::custom_binary_operation","mem_size":152,"wire_size":6},
>    {"name":"steemit::protocol::witness_update_operation","mem_size":128,"wire_size":73},
>    {"name":"steemit::protocol::escrow_transfer_operation","mem_size":128,"wire_size":48},
>    {"name":"steemit::protocol::custom_json_operation","mem_size":112,"wire_size":4},
>    {"name":"steemit::protocol::request_account_recovery_operation","mem_size":112,"wire_size":9},
>    {"name":"steemit::protocol::escrow_release_operation","mem_size":104,"wire_size":25},
>    {"name":"steemit::protocol::comment_options_operation","mem_size":96,"wire_size":23},
>    {"name":"steemit::protocol::author_reward_operation","mem_size":96,"wire_size":50},
>    {"name":"steemit::protocol::limit_order_create2_operation","mem_size":88,"wire_size":58},
>    {"name":"steemit::protocol::transfer_from_savings_operation","mem_size":88,"wire_size":23},
>    {"name":"steemit::protocol::reset_account_operation","mem_size":88,"wire_size":8},
>    {"name":"steemit::protocol::fill_transfer_from_savings_operation","mem_size":88,"wire_size":23},
>    {"name":"steemit::protocol::transfer_operation","mem_size":80,"wire_size":19},
>    {"name":"steemit::protocol::transfer_to_savings_operation","mem_size":80,"wire_size":19},
>    {"name":"steemit::protocol::curation_reward_operation","mem_size":80,"wire_size":19},
>    {"name":"steemit::protocol::fill_order_operation","mem_size":80,"wire_size":42},
>    {"name":"steemit::protocol::comment_benefactor_reward_operation","mem_size":80,"wire_size":19},
>    {"name":"steemit::protocol::vote_operation","mem_size":72,"wire_size":5},
>    {"name":"steemit::protocol::escrow_dispute_operation","mem_size":72,"wire_size":8},
>    {"name":"steemit::protocol::escrow_approve_operation","mem_size":72,"wire_size":9},
>    {"name":"steemit::protocol::limit_order_create_operation","mem_size":64,"wire_size":42},
>    {"name":"steemit::protocol::claim_reward_balance_operation","mem_size":64,"wire_size":49},
>    {"name":"steemit::protocol::comment_reward_operation","mem_size":64,"wire_size":18},
>    {"name":"steemit::protocol::fill_vesting_withdraw_operation","mem_size":64,"wire_size":34},
>    {"name":"steemit::protocol::custom_operation","mem_size":56,"wire_size":4},
>    {"name":"steemit::protocol::change_recovery_account_operation","mem_size":56,"wire_size":3},
>    {"name":"steemit::protocol::fill_convert_request_operation","mem_size":56,"wire_size":37},
>    {"name":"steemit::protocol::transfer_to_vesting_operation","mem_size":48,"wire_size":18},
>    {"name":"steemit::protocol::feed_publish_operation","mem_size":48,"wire_size":33},
>    {"name":"steemit::protocol::delete_comment_operation","mem_size":48,"wire_size":2},
>    {"name":"steemit::protocol::set_reset_account_operation","mem_size":48,"wire_size":3},
>    {"name":"steemit::protocol::delegate_vesting_shares_operation","mem_size":48,"wire_size":18},
>    {"name":"steemit::protocol::comment_payout_update_operation","mem_size":48,"wire_size":2},
>    {"name":"steemit::protocol::convert_operation","mem_size":40,"wire_size":21},
>    {"name":"steemit::protocol::account_witness_vote_operation","mem_size":40,"wire_size":3},
>    {"name":"steemit::protocol::set_withdraw_vesting_route_operation","mem_size":40,"wire_size":5},
>    {"name":"steemit::protocol::challenge_authority_operation","mem_size":40,"wire_size":3},
>    {"name":"steemit::protocol::withdraw_vesting_operation","mem_size":32,"wire_size":17},
>    {"name":"steemit::protocol::account_witness_proxy_operation","mem_size":32,"wire_size":2},
>    {"name":"steemit::protocol::liquidity_reward_operation","mem_size":32,"wire_size":17},
>    {"name":"steemit::protocol::interest_operation","mem_size":32,"wire_size":17},
>    {"name":"steemit::protocol::return_vesting_delegation_operation","mem_size":32,"wire_size":17},
>    {"name":"steemit::protocol::producer_reward_operation","mem_size":32,"wire_size":17},
>    {"name":"steemit::protocol::limit_order_cancel_operation","mem_size":24,"wire_size":5},
>    {"name":"steemit::protocol::prove_authority_operation","mem_size":24,"wire_size":2},
>    {"name":"steemit::protocol::cancel_transfer_from_savings_operation","mem_size":24,"wire_size":5},
>    {"name":"steemit::protocol::decline_voting_rights_operation","mem_size":24,"wire_size":2},
>    {"name":"steemit::protocol::shutdown_witness_operation","mem_size":16,"wire_size":1},
>    {"name":"steemit::protocol::hardfork_operation","mem_size":4,"wire_size":4}
> ]
> Size of block header: 104 46
> 1303240ms th_a       main.cpp:111                  main                 ] sizeof(signed_block): 200
> 1303240ms th_a       main.cpp:112                  main                 ] fc::raw::pack_size(signed_block()): 112
